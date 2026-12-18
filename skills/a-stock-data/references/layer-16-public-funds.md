> 本文件 = 单文件版 SKILL.md 的 Layer 16 章节，§ 编号与原文一致；跨层 § 引用与文件的对应关系见主 SKILL.md「端点路由速查」。
> 依赖：东财端点须先执行 `references/common.md` 的共用 helper（`em_get` / `EM_SESSION` / `norm_ticker` 等）；V3.9.0 及之后新增的端点另需其中的 `V39_RETRY_SESSION`。

## Layer 16: 公募基金层（V3.11.0 新增）

天天基金（东财旗下）公开接口，全部走 `em_get()` 限流。覆盖场外基金、ETF、LOF、QDII、FOF、货币基金。

| 函数 | 拿什么 |
|---|---|
| `fund_list()` | 全部基金代码、简称、类型（约 3 万条，各份额分开） |
| `fund_nav(code, start, end, limit)` | 历史净值、累计净值、日增长率、申赎状态、分红 |
| `fund_holdings(code, year)` | 各季度末前十大重仓股（含港股、美股） |
| `fund_rank(kind, sort, limit)` | 开放式基金业绩排行 |

> - 净值每页固定 20 条、一页一秒：取最近 200 条约 12 秒，十年约两分钟。只要区间就传 `start` / `end`。
> - **货币基金的 `nav` 列是每万份收益、`acc_nav` 列是七日年化**（`money_fund=True`），不是净值。
> - ETF 的累计净值可能小于单位净值（份额折算造成，如 510300），不是错误。算长期收益要用分红和折算，别直接比单位净值。
> - 持仓只有定期报告披露的前十大，季末后 15 个工作日左右才有；排行是过去的涨幅，不代表以后。
> - ETF 的场内价格走 §1.9 / §1.2，一篮子成分走 §4.8，份额走 §4.7。

<!-- v311-fund:start -->
```python
import json
from datetime import datetime, timedelta, timezone
from html import unescape

FUND_REFERER = "https://fundf10.eastmoney.com/"
FUND_RANK_TYPES = {"all": "all", "stock": "gp", "mixed": "hh", "bond": "zq", "index": "zs", "qdii": "qdii", "fof": "fof"}


def _fund_get(url, params=None, referer=FUND_REFERER):
    """天天基金（东财旗下）请求：同样走 em_get 限流。"""
    try:
        response = em_get(url, params=params, headers={"Referer": referer}, timeout=40)
        response.raise_for_status()
    except requests.RequestException as exc:
        raise RuntimeError(f"天天基金请求失败: {type(exc).__name__}: {exc}") from exc
    return response


def _fund_code(code):
    text = str(code).strip()
    if not re.fullmatch(r"[0-9]{6}", text):
        raise ValueError(f"基金代码要 6 位数字，收到 {code!r}")
    return text


@_v39_contract
def fund_list():
    """全部公募基金的代码、简称、类型（含已清盘以外的各份额，约 3 万条；文件约 3.5 MB）。"""
    url = "https://fund.eastmoney.com/js/fundcode_search.js"
    text = _fund_get(url).content.decode("utf-8-sig", "replace")
    match = re.search(r"=\s*(\[.*\])\s*;?\s*$", text, re.S)
    try:
        data = json.loads(match.group(1)) if match else None
    except ValueError:
        data = None
    if not data or not all(isinstance(r, list) and len(r) == 5 and re.fullmatch(r"[0-9]{6}", str(r[0])) for r in data):
        raise RuntimeError("天天基金代码表格式改变")
    if len({r[0] for r in data}) != len(data):
        raise RuntimeError("天天基金代码表里有重复的代码")
    return _v39_frame([{"code": r[0], "name": r[2], "type": r[3]} for r in data], "eastmoney", url)


@_v39_contract
def fund_nav(code, start=None, end=None, limit=200):
    """公募基金历史净值（场外、ETF、LOF、货币基金都行），新的在前。

    start / end 不给时取最近 limit 条；给了就取整个区间（来源每页固定 20 条，一页一秒，跨十年约两分钟）。
    普通基金：nav 单位净值、acc_nav 累计净值、change_pct 日增长率。
    货币基金（money_fund=True）：nav 列是每万份收益（元）、acc_nav 列是七日年化（%），不是净值，别拿去算收益率。
    dividend 是当天的分红送配说明，没有为 None。
    """
    code = _fund_code(code)
    limit = int(limit)
    if limit < 1:
        raise ValueError("limit 必须 ≥ 1")
    begin, stop = _v39_date(start) if start else "", _v39_date(end) if end else ""
    if begin and stop and begin > stop:
        raise ValueError("start 不能晚于 end")
    url, rows, page, total = "https://api.fund.eastmoney.com/f10/lsjz", [], 1, None
    while total is None or len(rows) < total:
        payload = _v39_json(_fund_get(url, {"fundCode": code, "pageIndex": page, "pageSize": 20,
                                            "startDate": begin, "endDate": stop}))
        if not isinstance(payload, dict) or payload.get("ErrCode") != 0 or not isinstance(payload.get("Data"), dict):
            raise RuntimeError(f"天天基金净值返回错误: {str(payload)[:160]}")
        count = _v39_count(payload["TotalCount"], "净值总条数")
        if total is not None and count != total:
            raise RuntimeError("翻页时净值总条数变了，请重试")
        total, data = count, payload["Data"]
        if total == 0:
            raise ValueError(f"没有 {code} 的净值（代码不存在 / 区间内没有净值）")
        batch = _v39_rows(data.get("LSJZList"), "净值")
        if not batch:
            raise RuntimeError(f"净值第 {page} 页是空的，应有 {total} 条、只拿到 {len(rows)} 条")
        if rows and (data.get("SYType") == "每万份收益") != money:
            raise RuntimeError("翻页时净值的收益类型变了，请重试")
        money = data.get("SYType") == "每万份收益"
        for rec in batch:
            day = _v39_src_date(rec["FSRQ"])
            if (rows and day >= rows[-1]["date"]) or (begin and day < begin) or (stop and day > stop):
                raise RuntimeError(f"净值日期 {day} 重复、乱序或不在请求区间里，结果不可信")
            rows.append({"code": code, "date": day, "nav": _v39_num(rec["DWJZ"]), "acc_nav": _v39_num(rec["LJJZ"]),
                         "change_pct": _v39_num(rec["JZZZL"]), "purchase": rec["SGZT"], "redeem": rec["SHZT"],
                         "dividend": rec.get("FHSP") or None, "money_fund": money})
        if len(rows) > total:
            raise RuntimeError(f"净值应有 {total} 条，实际 {len(rows)} 条")
        if not begin and not stop and len(rows) >= limit:
            rows = rows[:limit]
            break
        page += 1
    else:
        if len(rows) != total:
            raise RuntimeError(f"净值应有 {total} 条，实际 {len(rows)} 条")
    return _v39_frame(rows, "eastmoney", url)


@_v39_contract
def fund_holdings(code, year):
    """公募基金某一年各季度末的前十大重仓股：占净值比例 %、持股数（万股）、市值（万元）。

    港股、美股也在里面（market 列是东财的市场号：1 沪、0 深北、116 港、105/106/107 美）。
    债券型、货币型基金没有股票持仓，返回空表。只有定期报告披露的前十大，不是完整持仓。
    """
    code, year = _fund_code(code), int(year)
    url = "https://fundf10.eastmoney.com/FundArchivesDatas.aspx"
    text = _fund_get(url, {"type": "jjcc", "code": code, "topline": 10, "year": year, "month": ""}
                     ).content.decode("utf-8", "replace")
    match = re.search(r'content:"(.*)",arryear:\[([0-9,]*)\],curyear:([0-9]+)', text, re.S)
    if not match:
        raise RuntimeError("天天基金持仓页格式改变")
    rows = []
    if match.group(1) and int(match.group(3)) != year:
        raise ValueError(f"{code} 没有 {year} 年的持仓（来源给的是 {match.group(3)} 年）")
    boxes = re.split(r"<div class=['\"]boxitem", match.group(1))[1:]
    if match.group(1).strip() and not boxes:
        raise RuntimeError(f"天天基金 {code} 的持仓页有内容却没有认出季度，格式可能已变")
    for box in boxes:
        stamp = re.search(r"截止至：<font[^>]*>([0-9-]+)<", box)
        head = [re.sub(r"<[^>]+>", "", h) for h in re.findall(r"<th[^>]*>(.*?)</th>", box, re.S)]
        if not stamp or head[:3] != ["序号", "股票代码", "股票名称"] or [h[:3] for h in head[-3:]] != ["占净值", "持股数", "持仓市"]:
            raise RuntimeError(f"天天基金持仓表头改变: {head}")
        if not re.fullmatch(rf"{year}-(03-31|06-30|09-30|12-31)", stamp.group(1)):
            raise RuntimeError(f"天天基金持仓的报告日 {stamp.group(1)} 不是 {year} 年的季末")
        lines = re.findall(r"<tr[^>]*>\s*<td[^>]*>(.*?)</tr>", box, re.S)
        if not lines:
            raise RuntimeError(f"天天基金 {code} 有 {stamp.group(1)} 的持仓表头却没有读到行，格式可能已变")
        for rank, line in enumerate(lines, 1):
            cells = ["" if "<td" not in "<td>" + c else re.sub(r"<[^>]+>", "", c).strip()
                     for c in re.split(r"</td>\s*<td[^>]*>", line)]
            market = re.search(r"/unify/r/([0-9]+)\.", line)
            if len(cells) != len(head) or _v39_count(cells[0], "序号") != rank:
                raise RuntimeError(f"天天基金持仓行的列数或序号不对: {cells}")
            rows.append({"fund": code, "report_date": _v39_src_date(stamp.group(1)), "rank": rank,
                         "code": cells[1], "name": unescape(cells[2]), "market": market.group(1) if market else None,
                         "pct_of_nav": _v39_num(cells[-3].rstrip("%")), "shares_wan": _v39_num(cells[-2]),
                         "value_wan": _v39_num(cells[-1])})
    return _v39_frame(rows, "eastmoney", url, None if rows else
                      ["fund", "report_date", "rank", "code", "name", "market", "pct_of_nav", "shares_wan", "value_wan"])


@_v39_contract
def fund_rank(kind="all", sort="1y", limit=100):
    """开放式基金业绩排行。kind: all / stock / mixed / bond / index / qdii / fof；sort: 1d 1w 1m 3m 6m 1y 2y 3y ytd since。

    涨幅都是百分数，按历史净值算，不代表以后；不含货币基金和部分场内基金。
    """
    sorts = {"1d": "rzdf", "1w": "zzf", "1m": "1yzf", "3m": "3yzf", "6m": "6yzf", "1y": "1nzf", "2y": "2nzf",
             "3y": "3nzf", "ytd": "jnzf", "since": "lnzf"}
    if kind not in FUND_RANK_TYPES or sort not in sorts:
        raise ValueError(f"kind 只能是 {' / '.join(FUND_RANK_TYPES)}；sort 只能是 {' / '.join(sorts)}")
    if not 1 <= int(limit) <= 500:
        raise ValueError("limit 范围 1–500")
    today = datetime.now(timezone(timedelta(hours=8))).date()
    url = "https://fund.eastmoney.com/data/rankhandler.aspx"
    text = _fund_get(url, {"op": "ph", "dt": "kf", "ft": FUND_RANK_TYPES[kind], "rs": "", "gs": 0, "sc": sorts[sort],
                           "st": "desc", "sd": (today - timedelta(days=365)).isoformat(), "ed": today.isoformat(),
                           "qdii": "", "tabSubtype": ",,,,,", "pi": 1, "pn": int(limit), "dx": 1},
                     "https://fund.eastmoney.com/data/fundranking.html").content.decode("utf-8", "replace")
    match = re.search(r"datas:(\[.*?\]),allRecords:([0-9]+)", text, re.S)
    if not match:
        raise RuntimeError(f"天天基金排行格式改变: {text[:160]}")
    names = ("nav", "acc_nav", "chg_1d", "chg_1w", "chg_1m", "chg_3m", "chg_6m", "chg_1y", "chg_2y", "chg_3y", "chg_ytd", "chg_since")
    try:
        lines = json.loads(match.group(1))
    except ValueError as exc:
        raise RuntimeError("天天基金排行不是有效的 JSON，格式可能已变") from exc
    rows = []
    for line in lines:
        cells = line.split(",")
        if len(cells) < 17 or not re.fullmatch(r"[0-9]{6}", cells[0]):
            raise RuntimeError(f"天天基金排行行格式改变: {line[:120]}")
        rows.append({"code": cells[0], "name": cells[1], "date": _v39_src_date(cells[3]) if cells[3] else None,
                     **{k: _v39_num(v) for k, v in zip(names, cells[4:16])}, "established": cells[16] or None})
    if len(rows) != min(int(limit), _v39_count(match.group(2), "排行总数")):
        raise RuntimeError(f"天天基金排行应有 {min(int(limit), int(match.group(2)))} 条，实际 {len(rows)} 条")
    if len({r["code"] for r in rows}) != len(rows):
        raise RuntimeError("天天基金排行里有重复的代码")
    return _v39_frame(rows, "eastmoney", url)
```
<!-- v311-fund:end -->

```python
funds = fund_list()
nav = fund_nav("110011", start="2026-01-01")
top10 = fund_holdings("110011", 2026)
best = fund_rank("index", "1y", 50)
```

---
