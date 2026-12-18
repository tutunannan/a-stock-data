> 本文件 = 单文件版 SKILL.md 的 Layer 11 章节，§ 编号与原文一致；跨层 § 引用与文件的对应关系见主 SKILL.md「端点路由速查」。
> 依赖：东财端点须先执行 `references/common.md` 的共用 helper（`em_get` / `EM_SESSION` / `norm_ticker` 等）；V3.9.0 及之后新增的端点另需其中的 `V39_RETRY_SESSION`。

## Layer 11: 宏观与利率层（社融 / PMI / 收益率曲线 / 回购利率 / LPR / 宏观日历）

> A股是流动性驱动市场，社融是**领先指标**、PMI 是**同步指标**。两者都由官方直接发布，零鉴权。
> ⚠️ 本层是**月频**数据，不要当日频信号用；发布日固定（社融次月中旬、PMI 月末），
> 未发布月份**不会**出现在返回里（见下方 fail-fast 说明）。
>
> **社融支持范围：2021 年起**（2026-08-19 实测 2021~2026 六年全部可解析，每年 12 行且不跨年）。
> 2020 及更早是旧版式——表头与项目名合并在一个单元格、且附表带「2017 年以来」的历史区，
> 传入这些年份会**抛错而不是返回可疑数据**。

### 11.1 人民银行 — 社会融资规模增量

**核心价值：** 官方口径的全社会流动性投放，A股中期最重要的宏观变量。中英双语 12 列。

**链路是三级跳**（索引 → 年份页 → 专题页 → xls 附件），任何一级结构变更都会 fail-fast 抛错，不静默返回空。

```python
import io
import re
from typing import Optional

import pandas as pd
import requests

_UA = {"User-Agent": "Mozilla/5.0"}
PBC_BASE = "https://www.pbc.gov.cn"
PBC_INDEX = f"{PBC_BASE}/diaochatongjisi/116219/116319/index.html"


def _macro_get(url: str, timeout: int = 30) -> str:
    r = requests.get(url, headers=_UA, timeout=timeout)
    r.raise_for_status()
    r.encoding = r.apparent_encoding or "utf-8"
    return r.text


def _abs_pbc(href: str) -> str:
    return href if href.startswith("http") else PBC_BASE + href


def pboc_social_financing(year: Optional[int] = None) -> pd.DataFrame:
    """人民银行「社会融资规模增量统计表」— 月度，单位亿元；year=None 取最新年"""
    idx = _macro_get(PBC_INDEX)
    years = re.findall(r"""href=["']([^"']+)["'][^>]*>\s*(\d{4})年统计数据\s*</a>""", idx)
    if not years:
        raise RuntimeError("人民银行索引页未找到「XXXX年统计数据」链接，页面结构可能已变更")
    table = {int(y): href for href, y in years}
    target = max(table) if year is None else year
    if target not in table:
        raise ValueError(f"人民银行无 {target} 年数据，可选年份: {sorted(table, reverse=True)[:8]}")

    ypage = _macro_get(_abs_pbc(table[target]))
    topics = re.findall(r"""href=["']([^"']+)["'][^>]*>\s*(社会融资规模)\s*</a>""", ypage)
    if not topics:
        raise RuntimeError(f"{target} 年页未找到「社会融资规模」专题链接")

    tpage = _macro_get(_abs_pbc(topics[0][0]))
    books = re.findall(r"""href=["']([^"']+\.xlsx?)["']""", tpage)
    if not books:
        raise RuntimeError(f"{target} 年社融专题页未找到 xls/xlsx 附件")

    content = requests.get(_abs_pbc(books[0]), headers=_UA, timeout=60).content
    raw = pd.read_excel(io.BytesIO(content), header=None)

    start = None                      # 表头是中英双行 + 单位说明，用「月份」列定位数据起点
    for i in range(len(raw)):
        if str(raw.iloc[i, 0]).strip() == "月份":
            start = i
            break
    if start is None:
        raise RuntimeError(
            f"{target} 年社融表没有独立的「月份」表头单元格。"
            "**2020 及更早采用旧版式**（表头与项目名合并在同一单元格，且附表含 2017 年以来的历史区），"
            "本端点仅支持 **2021 年起**（2026-08-19 实测 2021~2026 全部可解析）。"
        )

    cols = ["month", "afre_total", "rmb_loans", "fx_loans", "entrusted_loans",
            "trust_loans", "undiscounted_bankers_acceptance", "corporate_bonds",
            "government_bonds", "equity_financing", "abs_by_depository", "loans_written_off"]
    df = raw.iloc[start + 3:].copy().iloc[:, :len(cols)]
    df.columns = cols
    df = df[df["month"].astype(str).str.match(r"^\d{4}\.\d{1,2}$", na=False)].copy()
    for c in cols[1:]:
        df[c] = pd.to_numeric(df[c], errors="coerce")

    def _month_label(v):
        """`2026.01` → 2026-01；`2026.1` → 2026-10。

        Excel 把 `2026.10` 的尾零吃掉读成浮点 `2026.1`，与 1 月的 `2026.01` 撞车。
        1 月在表里始终写作两位 `.01`，因此**单个小数位必然是被吃了尾零的 x0 月**。
        按单元格逐行解析（而不是按行序编号），跨年工作簿也不会错位。
        """
        m = re.match(r"^(\d{4})\.(\d{1,2})$", str(v).strip())
        if not m:
            return None
        year_s, mon_s = m.group(1), m.group(2)
        if len(mon_s) == 1:
            mon_s += "0"
        return f"{year_s}-{int(mon_s):02d}"

    df["month"] = [_month_label(v) for v in df["month"]]
    df = df[df["month"].notna()]
    # 旧工作簿底部会附「表1：2017年以来各月…」的历史区，只保留目标年，防跨年污染
    df = df[df["month"].str.startswith(f"{target}-")].reset_index(drop=True)

    # 未发布月份整行为空 —— 必须丢掉，否则调用方会把 12 行当成 12 个月的真数据。
    df = df.dropna(subset=["afre_total"]).reset_index(drop=True)
    if df.empty:
        raise RuntimeError(f"社融表解析后无有效月份（{target} 年），格式可能已变更")
    return df


# 用法
df = pboc_social_financing()          # 最新年（只含已发布月份）
print(df[["month", "afre_total", "rmb_loans", "government_bonds"]].to_string(index=False))
# 实测 2026-08-19：返回 7 行（2026-01 ~ 2026-07），2026-01 社融增量 72,185 亿
# 全部 12 列：month / afre_total(社融增量) / rmb_loans(人民币贷款) / fx_loans(外币贷款) /
#   entrusted_loans(委托贷款) / trust_loans(信托贷款) /
#   undiscounted_bankers_acceptance(未贴现银行承兑汇票) / corporate_bonds(企业债券) /
#   government_bonds(政府债券) / equity_financing(非金融企业境内股票融资) /
#   abs_by_depository(存款类金融机构ABS) / loans_written_off(贷款核销)

hist = pboc_social_financing(2024)    # 指定年份
print(len(hist), "个月, 全年社融增量", f"{hist['afre_total'].sum():,.0f}", "亿元")
# 实测：12 个月, 322,588 亿元
```

---

### 11.2 国家统计局 — 采购经理指数 PMI

**核心价值：** 制造业景气度同步指标，50 是荣枯线。月末发布，比上市公司财报早一个季度反映景气。

```python
import re

import requests

NBS_INDEX = "https://www.stats.gov.cn/sj/zxfb/"
_UA = {"User-Agent": "Mozilla/5.0"}


def _macro_get(url: str, timeout: int = 30) -> str:
    """与 §11.1 同名同实现 —— 本块按「端点路由速查」单独取用时也能独立跑，
    不必先执行 §11.1。两处同时执行时后定义覆盖前者，行为一致，无副作用。"""
    r = requests.get(url, headers=_UA, timeout=timeout)
    r.raise_for_status()
    r.encoding = r.apparent_encoding or "utf-8"
    return r.text


def nbs_pmi() -> dict:
    """国家统计局最新 PMI — 制造业 / 非制造业商务活动 / 综合产出 + 大中小型企业"""
    idx = _macro_get(NBS_INDEX)
    links = re.findall(r'<a[^>]+href="([^"]+)"[^>]*>\s*([^<]{6,80}?)\s*</a>', idx)
    hit = next(((u, t) for u, t in links if "采购经理指数" in t), None)
    if not hit:
        raise RuntimeError("国家统计局最新发布页未找到「采购经理指数」条目")
    href, title = hit
    url = href if href.startswith("http") else NBS_INDEX + href.lstrip("./")

    html = _macro_get(url)
    text = re.sub(r"<(script|style)[^>]*>.*?</\1>", "", html, flags=re.S)
    text = re.sub(r"<[^>]+>", "", text)
    # 🔴 正文是全角括号且**括号内带空格**（`（ PMI ）为 49.2%`）。
    #    必须把空白**整个删掉**；只做「压成单个空格」会一条都匹配不到。
    text = re.sub(r"[\s\u3000\xa0]+", "", text)

    def grab(pat):
        m = re.search(pat, text)
        return float(m.group(1)) if m else None

    ym = re.search(r"(\d{4})年(\d{1,2})月", title)

    # 分档措辞统计局用过三种版式，逐层回退；解析不到留 None（属可选字段）。
    #   ① 全合并：大、中、小型企业PMI分别为 A%、B%和C%
    #   ② 半拆：  大型企业PMI为 A%…；中、小型企业PMI分别为 B%和C%
    #   ③ 全拆：  大型企业PMI为 A%…；中型企业PMI为 B%…；小型企业PMI为 C%
    # 注：③ 的单条正则要求「…企业PMI为」，不会误匹配 ①② 里的「…企业PMI分别为」。
    large = medium = small = None
    combined = re.search(r"大、中、小型企业PMI分别为([\d.]+)%、([\d.]+)%和([\d.]+)%", text)
    if combined:
        large, medium, small = (float(x) for x in combined.groups())
    else:
        m_ms = re.search(r"中、小型企业PMI分别为([\d.]+)%和([\d.]+)%", text)
        if m_ms:                            # ② 中小型合并一句
            medium, small = (float(x) for x in m_ms.groups())
        for _name, _pat in (("large", r"大型企业PMI为([\d.]+)%"),
                            ("medium", r"中型企业PMI为([\d.]+)%"),
                            ("small", r"小型企业PMI为([\d.]+)%")):
            _m = re.search(_pat, text)      # ③ 各自单独成句
            if _m:
                _v = float(_m.group(1))
                if _name == "large":
                    large = _v
                elif _name == "medium" and medium is None:
                    medium = _v
                elif _name == "small" and small is None:
                    small = _v

    result = {
        "title": title.strip(),
        "period": f"{ym.group(1)}-{int(ym.group(2)):02d}" if ym else None,
        "manufacturing_pmi": grab(r"(?<!非)制造业采购经理指数（PMI）为([\d.]+)%"),
        "non_manufacturing_pmi": grab(r"非制造业商务活动指数为([\d.]+)%"),
        "composite_pmi": grab(r"综合PMI产出指数为([\d.]+)%"),
        "pmi_large": large,
        "pmi_medium": medium,
        "pmi_small": small,
        "source_url": url,
    }
    # 三个主指标是本端点的承诺输出，解析不到必须 fail-fast ——
    # 统计局改一次措辞就静默返回一串 None，调用方会当成「本月没数据」。
    core = ("manufacturing_pmi", "non_manufacturing_pmi", "composite_pmi")
    absent = [k for k in core if result[k] is None]
    if absent:
        raise RuntimeError(
            f"PMI 正文措辞可能已变更，无法解析 {absent}；请核对页面：{url}"
        )
    return result


# 用法
p = nbs_pmi()
print(p["period"], "制造业", p["manufacturing_pmi"], "非制造业", p["non_manufacturing_pmi"])
# 实测 2026-08-19：2026-07 制造业 49.2 / 非制造业 49.0 / 综合 49.3
#                  大型 49.5 / 中型 49.7 / 小型 47.4（均在荣枯线下）
```

> **解读口径：** PMI > 50 扩张、< 50 收缩；连续两月同向才算趋势。
> 大/中/小型企业分档能看结构分化——小型企业长期低于大型是常态，看的是**差值变化**不是绝对值。

### 11.3 中债收益率曲线 — 国债 / 商业银行 AAA / 中短票 AAA（V3.9.0 新增）

中央结算公司官方数据，3 月到 30 年共 8 档期限，单位 %。`curve='all'` 一次返回三条曲线（按 `curve` 列区分）。
官网单次查询超过 1 年会静默返回 0 行，本函数按 360 天切片；一周以上的切片 0 行视为接口口径变化并抛错。
中短期票据曲线没有 30 年，该列为 None。三条曲线的起点不同（国债 2006-03-01、中短票 2006-12-25、商业银行 2009-12-24，2026-09-20 实测），
start 更早时从起点开始取；每段返回的日期必须落在该段内，`all` 模式按起点核对**返回的每一天**该有的曲线是否齐全，不齐抛 `RuntimeError`。
中债不公布债券市场交易日历、页面也没有总条数，整天缺失无法判定（只有整段 7 天以上 0 行才报错）。

<!-- v39-chinabond:start -->
```python
import re
from datetime import date, datetime, timedelta

CHINABOND_HISTORY_URL = "https://yield.chinabond.com.cn/cbweb-pbc-web/pbc/historyQuery"
CHINABOND_CURVES = {"all": "ycqx", "treasury": "hzsylqx", "bank_aaa": "syyhsylqx", "mtn_aaa": "zdqpjsylqx"}
_CHINABOND_HEADER = ["曲线名称", "日期", "3月", "6月", "1年", "3年", "5年", "7年", "10年", "30年"]
_CHINABOND_TENORS = ["3m", "6m", "1y", "3y", "5y", "7y", "10y", "30y"]
CHINABOND_CURVE_NAMES = {"treasury": "中债国债收益率曲线", "bank_aaa": "中债商业银行普通债收益率曲线(AAA)",
                         "mtn_aaa": "中债中短期票据收益率曲线(AAA)"}
# 官网上各曲线的第一天（2026-09-20 实测）；all 模式按日期核对当天应有的曲线是否齐全
CHINABOND_FIRST_DAY = {"treasury": "2006-03-01", "mtn_aaa": "2006-12-25", "bank_aaa": "2009-12-24"}


@_v39_contract
def chinabond_yield_curve(start, end=None, curve="all"):
    """中债收益率曲线（中央结算公司官方）— 国债 / 商业银行普通债 AAA / 中短期票据 AAA。

    curve: 'all' / 'treasury'（国债）/ 'bank_aaa' / 'mtn_aaa'。收益率单位为 %。
    期限 3 月到 30 年共 8 档；中短期票据曲线没有 30 年，该列为 None。
    官网单次查询超过 1 年会静默返回 0 行，本函数按 360 天切片。
    各曲线起点：国债 2006-03-01、中短期票据 2006-12-25、商业银行 2009-12-24；
    start 早于起点时从起点开始取。all 模式下 2006-03-01 至 2006-12-24 每天只有国债一条，
    2006-12-25 至 2009-12-23 每天两条（国债 + 中短期票据），2009-12-24 起三条；
    返回的每一天都按这个规则核对曲线是否齐全，缺一条抛 RuntimeError。
    中债不公布债券市场交易日历，页面也没有总条数，所以整天缺失（某个交易日一条都没返回）
    无法判定，只有整段切片 7 天以上 0 行才报错；需要严格逐日核对请自备交易日历比对 date 列。
    """
    if curve not in CHINABOND_CURVES:
        raise ValueError("curve 只能是 " + " / ".join(CHINABOND_CURVES))
    first = datetime.strptime(_v39_date(start), "%Y-%m-%d").date()
    last = datetime.strptime(_v39_date(end), "%Y-%m-%d").date() if end else date.today()
    if first > last:
        raise ValueError("start 不能晚于 end")
    wanted = [k for k in CHINABOND_CURVE_NAMES if curve in ("all", k)]
    begin = datetime.strptime(min(CHINABOND_FIRST_DAY[k] for k in wanted), "%Y-%m-%d").date()
    if last < begin:
        raise ValueError(f"中债 {curve} 曲线从 {begin} 起才有数据")
    first = max(first, begin)
    by_name = {CHINABOND_CURVE_NAMES[k]: k for k in wanted}
    rows, cursor, url, seen = [], first, CHINABOND_HISTORY_URL, {}
    while cursor <= last:
        stop = min(cursor + timedelta(days=359), last)
        response = _v39_http(CHINABOND_HISTORY_URL,
                             params={"startDate": cursor.isoformat(), "endDate": stop.isoformat(),
                                     "gjqx": 0, "qxId": CHINABOND_CURVES[curve], "locale": "cn_ZH"})
        text = re.sub(r"<!--.*?-->", "", response.content.decode("utf-8", "replace"), flags=re.S)
        tables = text.split("<table")
        table_rows = re.findall(r"<tr[^>]*>(.*?)</tr>", tables[-1], re.S) if len(tables) > 2 else []
        cells = [[re.sub(r"<[^>]+>|\s+", "", c) for c in re.findall(r"<t[dh][^>]*>(.*?)</t[dh]>", r, re.S)]
                 for r in table_rows]
        if not cells or cells[0] != _CHINABOND_HEADER:
            raise RuntimeError("中债收益率页面表头改变，不能按原列序解析")
        chunk = 0
        for rec in cells[1:]:
            if len(rec) != len(_CHINABOND_HEADER):
                raise RuntimeError(f"中债收益率行列数不对: {rec}")
            day = _v39_src_date(rec[1])
            if not cursor.isoformat() <= day <= stop.isoformat():
                raise RuntimeError(f"中债 请求 {cursor}~{stop} 却返回了 {day} 的曲线，结果不可信")
            if rec[0] not in by_name:
                raise RuntimeError(f"中债 返回了未请求的曲线「{rec[0]}」（请求的是 {curve}）")
            seen.setdefault(day, set()).add(by_name[rec[0]])
            row = {"date": day, "curve": rec[0]}
            row.update({k: _v39_num(v) for k, v in zip(_CHINABOND_TENORS, rec[2:])})
            rows.append(row)
            chunk += 1
        if chunk == 0 and (stop - cursor).days >= 6:
            raise RuntimeError(f"中债 {cursor}~{stop} 一周以上却 0 行，接口口径可能变了")
        url = response.url
        cursor = stop + timedelta(days=1)
    if not rows:
        raise ValueError(f"{first}~{last} 没有中债收益率（区间内无交易日）")
    for day, keys in seen.items():
        expected = {k for k in wanted if CHINABOND_FIRST_DAY[k] <= day}
        if keys != expected:
            raise RuntimeError(f"中债 {day} 缺少曲线 {sorted(expected - keys)}，结果不完整")
    frame = _v39_frame(rows, "chinabond", url)
    frame = frame.sort_values(["date", "curve"]).reset_index(drop=True)
    if frame.duplicated(["date", "curve"]).any():
        raise RuntimeError("中债收益率出现重复的 日期+曲线")
    return frame
```
<!-- v39-chinabond:end -->

### 11.4 银行间回购定盘利率 FR / FDR（V3.9.0 新增）

中国货币网（外汇交易中心）官方 CSV：`kind='FR'` 全市场回购定盘利率 FR001 / FR007 / FR014（约近 3 年），
`kind='FDR'` 银银间 FDR001 / FDR007 / FDR014（约近 1 年）。单位 %。看资金面松紧的日频指标。

<!-- v39-repo-fixing:start -->
```python
CHINAMONEY_FIXING_URL = "https://www.chinamoney.com.cn/r/cms/www/chinamoney/data/currency/{name}-chrt.csv"


@_v39_contract
def repo_fixing_rates(kind="FR"):
    """银行间回购定盘利率（中国货币网 / 外汇交易中心官方）。

    kind='FR'：全市场回购定盘利率 FR001/FR007/FR014（约近 3 年）；
    kind='FDR'：银银间回购定盘利率 FDR001/FDR007/FDR014（约近 1 年）。单位 %。
    """
    names = {"FR": "frr", "FDR": "fdr"}
    kind = str(kind).upper()
    if kind not in names:
        raise ValueError("kind 只能是 'FR' 或 'FDR'")
    url = CHINAMONEY_FIXING_URL.format(name=names[kind])
    response = _v39_http(url, headers={"Referer": "https://www.chinamoney.com.cn/chinese/bkfrr/"})
    rows = []
    for line in response.content.decode("utf-8-sig").splitlines():
        if not line.strip():
            continue
        parts = line.split(",")
        # 每行是「日期,,,,,,隔夜,7天,14天」：中间 5 列恒为空，不为空说明格式改了
        if len(parts) != 9 or any(p.strip() for p in parts[1:6]):
            raise RuntimeError(f"货币网定盘利率 CSV 格式改变: {line[:60]}")
        # 三个期限都是核心指标：整行为空（'2026-09-18,,,,,,,,'）列数照样是 9，
        # 用 _v39_num 会返回日期有效、利率全 None 的行。实测 FR 748 行 / FDR 249 行零空值。
        rows.append({"date": _v39_src_date(parts[0]),
                     kind + "001": _v39_req_num(parts[6], f"{kind}001"),
                     kind + "007": _v39_req_num(parts[7], f"{kind}007"),
                     kind + "014": _v39_req_num(parts[8], f"{kind}014")})
    if not rows:
        raise RuntimeError(f"货币网 {kind} 定盘利率为空")
    frame = _v39_frame(rows, "chinamoney", url).sort_values("date").reset_index(drop=True)
    if frame.duplicated(["date"]).any():
        raise RuntimeError("定盘利率日期重复")
    return frame
```
<!-- v39-repo-fixing:end -->

### 11.5 LPR 贷款市场报价利率全历史（V3.9.0 新增）

东财数据中心。2013-10 至 2019-08 为旧机制的逐日 1 年期 LPR（`lpr_5y` 为 None，5 年期 2019-08-20 才设立）；
2019-08 改革后每月 20 日报价。同一报表里 2013 年前的行是旧贷款基准利率，已剔除。

<!-- v39-lpr:start -->
```python
@_v39_contract
def lpr_history():
    """贷款市场报价利率 LPR 全历史。单位 %。
    2013-10 至 2019-08 为旧机制的逐日 1 年期 LPR（lpr_5y 为 None，5 年期品种 2019-08-20 才设立）；
    2019-08 改革后每月 20 日报价。东财同一报表里还混着旧贷款基准利率调整行（实测最早 1991-04-21、最晚 2015-10-24，共 38 行），
    LPR 字段为空，已剔除；不为空却认不出的值会报错，不会返回空的 lpr_1y。"""
    rows = _em_datacenter_strict("RPTA_WEB_RATE", sort_columns="TRADE_DATE", sort_types="1",
                                 columns="TRADE_DATE,LPR1Y,LPR5Y")
    out = [{"date": _v39_src_date(str(r["TRADE_DATE"])[:10]), "lpr_1y": _v39_req_num(r["LPR1Y"], "LPR 1 年期"),
            "lpr_5y": _v39_num(r.get("LPR5Y"))}
           for r in rows if r.get("LPR1Y") is not None]
    if not out:
        raise RuntimeError("东财 LPR 报表里没有 LPR 数据")
    return _v39_frame(out, "eastmoney", DATACENTER_URL + "?reportName=RPTA_WEB_RATE")
```
<!-- v39-lpr:end -->

### 11.6 全球宏观日历（华尔街见闻）（V3.9.0 新增）

经济数据的公布值 / 预期 / 前值 + 重要事件（央行议息等）。区间含两端最多 92 天，接口单次只允许一周，本函数按 7 天切片。
`importance` 1–4，数字越大越重要（实测 4 = 工业增加值、社零这类头条数据）；0 = 见闻没评级（V3.10.5，#66：2026-11 实测 731 条里有 2 条，都是公司财报会、新品发布会这类事件），默认 `min_importance=1` 不含它们，要看就传 0；`kind`：`data` 经济数据 / `event` 事件。
已开始的整周返回 0 条说明接口异常，抛 `RuntimeError`；单日、周末或三周以后的日期可能确实没有条目，整个区间为空时抛 `ValueError`。

<!-- v39-macro-calendar:start -->
```python
from datetime import datetime, timedelta, timezone

WSCN_MACRO_URL = "https://api-one-wscn.awtmt.com/apiv1/finance/macrodatas"
_CN_TZ = timezone(timedelta(hours=8))


def _blank_none(value):
    """空串 → None；数值 0 与字符串 '0' 原样保留（`value or None` 会把数值 0 变成缺失）。"""
    return None if value is None or value == "" else value


@_v39_contract
def macro_calendar(start, end=None, country=None, min_importance=1):
    """全球宏观日历（华尔街见闻）— 经济数据公布值/预期/前值 + 重要事件。

    start/end: 'YYYY-MM-DD'（北京时间，含两端）；end 默认 start 后 6 天；区间含两端最多 92 天。
    接口单次只允许一周，本函数按 7 天切片。country 例: '中国' / '美国'；
    importance 1–4，数字越大越重要（实测 4 = 工业增加值、社零这类头条数据），0 = 没评级（少数公司事件）；
    min_importance 按它过滤，默认 1 不含没评级的，传 0 全要。
    kind: data=经济数据，event=事件。
    满 7 天且已开始的窗口 0 条抛 RuntimeError（实测过去任一周都有 150 条以上）；
    单日、周末或三周以后的日期可能确实为空（2026-09-19 周六 0 条），整个区间都没有条目时抛 ValueError；
    min_importance 只收 0–4，区间有条目但按 country / min_importance 筛完为空也抛 ValueError（不返回空表）。
    """
    first = datetime.strptime(_v39_date(start), "%Y-%m-%d").date()
    last = datetime.strptime(_v39_date(end), "%Y-%m-%d").date() if end else first + timedelta(days=6)
    if first > last or (last - first).days > 91:
        raise ValueError("区间需满足 start ≤ end 且含两端不超过 92 天")
    if isinstance(min_importance, bool) or str(min_importance) not in ("0", "1", "2", "3", "4"):
        raise ValueError("min_importance 只能是 0–4（数字越大越重要，0 = 连没评级的也要）")
    rows, cursor, url = {}, first, WSCN_MACRO_URL
    today = datetime.now(_CN_TZ).date()
    while cursor <= last:
        stop = min(cursor + timedelta(days=6), last)
        begin = int(datetime(cursor.year, cursor.month, cursor.day, tzinfo=_CN_TZ).timestamp())
        finish = int(datetime(stop.year, stop.month, stop.day, 23, 59, 59, tzinfo=_CN_TZ).timestamp())
        response = _v39_http(WSCN_MACRO_URL, params={"start": begin, "end": finish})
        payload = _v39_json(response)
        if not isinstance(payload, dict) or payload.get("code") != 20000:
            raise RuntimeError(f"华尔街见闻宏观日历返回错误: {str(payload)[:200]}")
        items = payload.get("data").get("items") if isinstance(payload.get("data"), dict) else None
        if items is None:
            items = []
        if not isinstance(items, list) or not all(isinstance(item, dict) for item in items):
            raise RuntimeError("华尔街见闻宏观日历的 items 不是由对象组成的列表，格式可能已变")
        if not items and stop - cursor == timedelta(days=6) and cursor <= today:
            raise RuntimeError(f"华尔街见闻 {cursor}~{stop} 宏观日历 0 条（整周不该为空），接口可能改了")
        for item in items:
            stamp = item.get("public_date")
            if "id" not in item or isinstance(stamp, bool) or not isinstance(stamp, (int, float)):
                raise RuntimeError(f"华尔街见闻宏观日历条目缺 id 或 public_date 格式改变: "
                                   f"id={item.get('id')!r} public_date={stamp!r}")
            try:
                when = datetime.fromtimestamp(stamp, _CN_TZ)
            except (ValueError, OverflowError, OSError) as exc:
                raise RuntimeError(f"华尔街见闻宏观日历时间戳无效: {stamp!r}") from exc
            # 每段只接受段内日期：接口若回了别的时间段（缓存 / 忽略参数），按 id 去重会把缺掉的几段静默吞掉
            if not cursor <= when.date() <= stop:
                raise RuntimeError(f"华尔街见闻 请求 {cursor}~{stop} 却返回了 {when:%Y-%m-%d} 的条目，结果不可信")
            # 各段互不重叠，2026-09-20 实测 31 周 5976 条没有重复 id；重复了按 id 存会静默丢掉一条
            level = item.get("importance")
            if isinstance(level, bool) or not isinstance(level, int) or level not in (0, 1, 2, 3, 4):
                # 不校验的话 importance=True/99 会照常出表，"2" 还会让下面的筛选漏出原生 TypeError
                raise RuntimeError(f"华尔街见闻宏观日历 importance 超出 0–4: {level!r}")
            if item["id"] in rows:
                raise RuntimeError(f"华尔街见闻宏观日历 id {item['id']!r} 出现两次，结果不可信")
            rows[item["id"]] = {
                "time": when.strftime("%Y-%m-%d %H:%M"),
                "country": item.get("country"), "title": item.get("title"),
                "kind": {"FD": "data", "FE": "event"}.get(item.get("calendar_type"), item.get("calendar_type")),
                "importance": level, "actual": _blank_none(item.get("actual")),
                "forecast": _blank_none(item.get("forecast")), "previous": _blank_none(item.get("previous")),
                "revised": _blank_none(item.get("revised")), "unit": item.get("unit") or None,
                "period": item.get("period") or None}
        url = response.url
        cursor = stop + timedelta(days=1)
    if not rows:
        raise ValueError(f"{first}~{last} 没有宏观日历条目（单日、周末或较远的未来日期可能确实没有）")
    frame = _v39_frame(sorted(rows.values(), key=lambda r: r["time"]), "wallstreetcn", url)
    if country:
        frame = frame[frame["country"] == country]
    frame = frame[frame["importance"].fillna(0) >= int(min_importance)].reset_index(drop=True)
    if frame.empty:     # 整个区间是有条目的，筛完没了：country 写错 / 重要度门槛太高
        raise ValueError(f"{first}~{last} 有条目，但 country={country!r} / min_importance={min_importance} "
                         "筛完是空的（country 例: '中国' / '美国'）")
    return frame
```
<!-- v39-macro-calendar:end -->

```python
curve = chinabond_yield_curve("2026-01-01", curve="treasury")
fr = repo_fixing_rates("FR")
lpr = lpr_history()
cal = macro_calendar("2026-09-21", country="中国", min_importance=3)
```

### 11.7 国家统计局数据库 — CPI / PPI / 工业 / 社零 / M2 / GDP……（V3.11.0 新增）

统计局新版「国家数据」网站的官方接口，全国口径、零鉴权。常用的 10 组给了名字，其余的用 `nbs_catalog()` 一级级往下找。

| `indicator` | 内容 | 频率 / 最早（实测） |
|---|---|---|
| `cpi` | 居民消费价格指数及八大类（上年同月 = 100） | 月 / 1998-01 |
| `ppi` | 工业生产者出厂价格指数（上年同月 = 100） | 月 / 1993-01 |
| `industrial` | 规上工业增加值同比、累计增长 | 月 / 1998-07 |
| `retail` | 社会消费品零售总额 | 月 / 1990-01 |
| `fixed_investment` | 固定资产投资、民间投资累计增长 | 月 / 1998-02 |
| `unemployment` | 城镇调查失业率（含分年龄） | 月 / 2018-01 |
| `money_supply` | M2 / M1 / M0 期末值与同比 | 月 / 1999-12 |
| `trade` | 进出口总值（千美元）与同比 | 月 / 1995-01 |
| `gdp` / `gdp_growth` | GDP 及分行业增加值（亿元）/ 同比指数（上年同期 = 100） | 季 / 1992Q1、1993Q1 |

> - 返回长表：`period` / `indicator` / `value` / `unit` / `table`，要宽表自己 `pivot`。没发布的期不返回（接口会给空值行，已跳过）。
> - **CPI / PPI 是指数不是涨幅**：100.6 = 同比涨 0.6%。分类口径每五年换一次，`cpi` 会自动把四段目录拼起来，但分类名跨段不完全相同。
> - 每年 1、2 月的工业、社零、投资统计局只发累计值，当月值缺是正常的。统计局会修订历史数，取到的是当前版本，不是当时首发的数。
> - 一次约 5 秒（要先走目录），CPI 跨段约 14 秒；别并发。PMI 仍用 §11.2（带大中小型企业分档）。

<!-- v311-nbs:start -->
```python
import json
from datetime import datetime, timedelta, timezone

NBS_BASE = "https://data.stats.gov.cn/dg/website/publicrelease/web/external"
_NBS_HEADERS = {"Referer": "https://data.stats.gov.cn/dg/website/page.html", "Content-Type": "application/json"}
_NBS_FREQ = {"month": (1, "MM"), "quarter": (2, "SS"), "year": (3, "YY")}
# 常用指标 → (频率, 目录路径)。最后一级按「开头相同」匹配：CPI 的目录按基期拆成四段，要一起取才是完整历史
NBS_PRESETS = {
    "cpi": ("month", ["价格指数", "居民消费价格分类指数(上年同月=100)", "全国居民消费价格分类指数(上年同月=100)"]),
    "ppi": ("month", ["价格指数", "工业生产者出厂价格分类指数", "工业生产者出厂价格指数(上年同月=100)"]),
    "industrial": ("month", ["工业", "规上工业增加值增长速度"]),
    "retail": ("month", ["国内贸易", "社会消费品零售总额"]),
    "fixed_investment": ("month", ["固定资产投资(不含农户)", "固定资产投资概况"]),
    "unemployment": ("month", ["城镇调查失业率", "城镇调查失业率"]),
    "money_supply": ("month", ["金融", "货币供应量"]),
    "trade": ("month", ["对外经济", "货物进出口总额"]),
    "gdp": ("quarter", ["国民经济核算", "国内生产总值(现价)"]),
    "gdp_growth": ("quarter", ["国民经济核算", "国内生产总值指数"]),
}


def _nbs_name(text):
    """目录名里夹着不规则空格和全半角括号，比较前统一。"""
    return re.sub(r"\s+", "", str(text)).replace("（", "(").replace("）", ")")


def _nbs_call(path, params=None, body=None):
    response = _v39_http(NBS_BASE + path, params=params, headers=_NBS_HEADERS, timeout=(10, 60),
                         method="POST" if body is not None else "GET",
                         data=json.dumps(body) if body is not None else None)
    payload = _v39_json(response)
    if not isinstance(payload, dict) or payload.get("success") is not True or payload.get("data") is None:   # 没有数据时是空列表，不是 null
        raise RuntimeError(f"国家统计局返回错误: {str(payload)[:160]}")
    return payload["data"]


def _nbs_children(pid, freq):
    return _v39_rows(_nbs_call("/new/queryIndexTreeAsync", {"pid": pid, "code": _NBS_FREQ[freq][0]}), "统计局目录")


def _nbs_leaf(node):
    if not isinstance(node["isLeaf"], bool):
        raise RuntimeError(f"统计局目录的 isLeaf 不再是布尔值: {node['isLeaf']!r}")
    return node["isLeaf"]


def _nbs_locate(path, freq):
    """按名字走目录，返回 (根 id, 最后一级匹配到的节点列表)。"""
    roots = _nbs_children("", freq)
    if not roots:
        raise RuntimeError("国家统计局目录是空的")
    root, nodes = roots[0]["_id"], [roots[0]]
    for depth, name in enumerate(path):
        children = _nbs_children(nodes[0]["_id"], freq)
        want = _nbs_name(name)
        nodes = [c for c in children if _nbs_name(c["name"]) == want]
        if not nodes and depth == len(path) - 1:
            nodes = [c for c in children if _nbs_name(c["name"]).startswith(want)]
        if not nodes:
            raise ValueError(f"统计局目录里没有「{name}」；这一级有: " + " / ".join(_nbs_name(c["name"]) for c in children))
    return root, nodes


@_v39_contract
def nbs_catalog(path=(), freq="month"):
    """浏览国家统计局数据目录：返回 path 这一级下面的条目名（is_leaf=True 的可以交给 nbs_data 取数）。"""
    if freq not in _NBS_FREQ:
        raise ValueError("freq 只能是 month / quarter / year")
    _, nodes = _nbs_locate(list(path), freq)
    rows = [{"name": _nbs_name(c["name"]), "is_leaf": _nbs_leaf(c)}
            for node in nodes for c in _nbs_children(node["_id"], freq)]
    return _v39_frame(rows, "nbs", NBS_BASE + "/new/queryIndexTreeAsync", ["name", "is_leaf"])


def _nbs_period(value, freq):
    """'2026' / '2026-11' / '2026Q3' → (接口的期码, 可比较的 6 位数字)。"""
    text = str(value).strip().upper()
    suffix = _NBS_FREQ[freq][1]
    if freq == "year":
        match = re.fullmatch(r"([0-9]{4})", text)
        if match:
            return text + suffix
    elif freq == "quarter":
        match = re.fullmatch(r"([0-9]{4})-?Q([1-4])", text)
        if match:
            return f"{match.group(1)}0{match.group(2)}{suffix}"
    else:
        match = re.fullmatch(r"([0-9]{4})-?(0[1-9]|1[0-2])", text)
        if match:
            return match.group(1) + match.group(2) + suffix
    raise ValueError(f"{value!r} 不是 {freq} 的写法：月 '2026-11'、季 '2026Q3'、年 '2026'")


@_v39_contract
def nbs_data(indicator, start, end=None, freq=None):
    """国家统计局数据库（官方，全国口径）：CPI / PPI / 工业 / 社零 / 投资 / 失业率 / M2 / 进出口 / GDP，以及目录里的任意指标。

    indicator: NBS_PRESETS 里的名字（'cpi' 'ppi' 'industrial' 'retail' 'fixed_investment' 'unemployment'
               'money_supply' 'trade' 'gdp' 'gdp_growth'），或 nbs_catalog() 一级级查到的目录路径列表（须同时给 freq）。
    start / end: 月 '2025-01'、季 '2025Q1'、年 '2020'；end 默认到今年底。
    返回长表：period / indicator / value / unit / table。还没发布的期不返回；一期都没有抛 ValueError。
    CPI、PPI 是「上年同月 = 100」的指数，100.6 表示同比涨 0.6%；统计局每年 1、2 月的工业和社零只发累计值。
    """
    if isinstance(indicator, str):
        if indicator not in NBS_PRESETS:
            raise ValueError("indicator 只能是 " + " / ".join(NBS_PRESETS) + "，或目录路径列表")
        preset_freq, path = NBS_PRESETS[indicator]
        if freq not in (None, preset_freq):
            raise ValueError(f"{indicator} 是 {preset_freq} 数据")
        freq = preset_freq
    else:
        path = list(indicator)
        if freq not in _NBS_FREQ or not path:
            raise ValueError("传目录路径时要同时给 freq：month / quarter / year")
    this_year = datetime.now(timezone(timedelta(hours=8))).year
    first = _nbs_period(start, freq)
    last = _nbs_period(end if end else {"month": f"{this_year}-12", "quarter": f"{this_year}Q4",
                                        "year": str(this_year)}[freq], freq)
    if first > last:
        raise ValueError("start 不能晚于 end")
    root, nodes = _nbs_locate(path, freq)
    rows = []
    for node in nodes:
        if not _nbs_leaf(node):
            raise ValueError(f"「{_nbs_name(node['name'])}」下面还有分类，请用 nbs_catalog() 再往下选一级")
        listing = _nbs_call("/new/queryIndicatorsByCid", {"cid": node["_id"], "dt": "", "name": ""})
        ids = [item["_id"] for item in _v39_rows(listing.get("list") if isinstance(listing, dict) else None, "统计局指标")]
        if not ids:
            raise RuntimeError(f"统计局「{_nbs_name(node['name'])}」没有指标")
        periods = _nbs_call("/stream/esData", body={
            "cid": node["_id"], "indicatorIds": ids, "daCatalogId": "", "showType": "1", "rootId": root,
            "das": [{"text": "全国", "value": "000000000000"}], "dts": [f"{first}-{last}"]})
        for period in _v39_rows(periods, "统计局数据"):
            stamp = str(period["code"])
            if not re.fullmatch(r"[0-9]{4}([0-9]{2})?" + _NBS_FREQ[freq][1], stamp) or not first <= stamp <= last:
                raise RuntimeError(f"统计局返回了请求区间以外的期 {stamp}")
            label = {"month": f"{stamp[:4]}-{stamp[4:6]}", "quarter": f"{stamp[:4]}Q{stamp[5:6]}",
                     "year": stamp[:4]}[freq]
            if not isinstance(period["values"], list):           # 还没发布的期也给空列表或空值，不给 null
                raise RuntimeError(f"统计局 {label} 的数据不是列表: {str(period['values'])[:80]}")
            for cell in _v39_rows(period["values"], "统计局数据"):
                value = _v39_num(cell["value"])
                if value is not None:
                    rows.append({"period": label, "indicator": _nbs_name(cell["i_showname"]), "value": value,
                                 "unit": None if cell.get("du_name") in ("无", "", None) else cell["du_name"],
                                 "table": _nbs_name(node["name"])})
    if not rows:
        raise ValueError(f"统计局在 {start}~{end or '现在'} 没有已发布的数据")
    frame = _v39_frame(rows, "nbs", NBS_BASE + "/stream/esData")
    if frame.duplicated(["period", "indicator", "table"]).any():
        raise RuntimeError("统计局同一期同一指标出现两次，结果不可信")
    return frame.sort_values(["period", "table", "indicator"]).reset_index(drop=True)
```
<!-- v311-nbs:end -->

```python
cpi = nbs_data("cpi", "2025-01")
head = cpi[cpi.indicator == "居民消费价格指数(上年同月=100)"][["period", "value"]]
gdp = nbs_data("gdp_growth", "2024Q1")
nbs_catalog([], "year")                                        # 年度数据有哪些大类
people = nbs_data(["人口", "总人口"], "2015", freq="year")     # 目录里的任意指标
```

### 11.8 人民币中间价与 Shibor — 外汇交易中心官方（V3.11.0 新增）

`cny_central_parity()` 25 个货币对的中间价（实测 2006 年起可取）；`shibor_rates()` 隔夜到 1 年 8 档（2006-10 起，单位 %）。
官网一次最多给一年，函数按 360 天自动切片。货币对照来源写法：`100JPY/CNY` 是 100 日元兑人民币，`CNY/KRW` 是 1 人民币兑韩元。

<!-- v311-chinamoney:start -->
```python
from datetime import datetime, timedelta, timezone

CHINAMONEY_API = "https://www.chinamoney.com.cn/ags/ms/"
CNY_PAIRS = ("USD/CNY EUR/CNY 100JPY/CNY HKD/CNY GBP/CNY AUD/CNY NZD/CNY SGD/CNY CHF/CNY CAD/CNY CNY/MOP CNY/MYR "
             "CNY/RUB CNY/ZAR CNY/KRW CNY/AED CNY/SAR CNY/HUF CNY/PLN CNY/DKK CNY/SEK CNY/NOK CNY/TRY CNY/MXN CNY/THB").split()
_SHIBOR_TENORS = {"ON": "on", "1W": "1w", "2W": "2w", "1M": "1m", "3M": "3m", "6M": "6m", "9M": "9m", "1Y": "1y"}


def _chinamoney_windows(start, end):
    """货币网一次最多给一年：按 360 天切片。"""
    first = datetime.strptime(_v39_date(start), "%Y-%m-%d").date()
    last = (datetime.strptime(_v39_date(end), "%Y-%m-%d").date() if end
            else datetime.now(timezone(timedelta(hours=8))).date())
    if first > last:
        raise ValueError("start 不能晚于 end")
    while first <= last:
        stop = min(first + timedelta(days=359), last)
        yield first.isoformat(), stop.isoformat()
        first = stop + timedelta(days=1)


def _chinamoney_call(path, params, referer):
    response = _v39_http(CHINAMONEY_API + path, params=params, headers={"Referer": referer},
                         session=V39_RETRY_SESSION)
    payload = _v39_json(response)
    data = payload.get("data") if isinstance(payload, dict) else None
    if not isinstance(data, dict) or str((payload.get("head") or {}).get("rep_code")) != "200":
        raise RuntimeError(f"货币网返回错误: {str(payload)[:160]}")
    if data.get("flagMessage"):
        raise RuntimeError(f"货币网拒绝了请求: {data['flagMessage']}")
    return data, _v39_rows(payload.get("records"), "货币网 records")


@_v39_contract
def cny_central_parity(start, end=None, pairs=("USD/CNY", "EUR/CNY", "100JPY/CNY", "HKD/CNY")):
    """人民币汇率中间价（外汇交易中心官方，每个交易日 9:15 公布）。返回长表 date / pair / rate。

    pairs: 货币对，写法照来源：'USD/CNY'、'100JPY/CNY'（100 日元兑人民币）、'CNY/KRW'（1 人民币兑韩元）等共 25 个；
           传 None 取全部。早年还没挂牌的货币对没有行。
    """
    wanted = list(pairs) if pairs is not None else None
    if wanted is not None and (isinstance(pairs, str) or not wanted or not set(wanted) <= set(CNY_PAIRS)):
        raise ValueError("pairs 要传货币对列表（取全部传 None），可选: " + " ".join(CNY_PAIRS))
    rows, url = [], CHINAMONEY_API + "cm-u-bk-ccpr/CcprHisNew"
    for begin, stop in _chinamoney_windows(start, end):
        page, pages, total, records, columns = 1, 1, None, [], []
        while page <= pages:
            data, batch = _chinamoney_call("cm-u-bk-ccpr/CcprHisNew", {
                "startDate": begin, "endDate": stop, "currency": ",".join(wanted or []), "pageNum": page,
                "pageSize": 50}, "https://www.chinamoney.com.cn/chinese/bkccpr/")
            size = (_v39_count(data["pageTotal"], "中间价页数"), _v39_count(data["total"], "中间价条数"))
            if page > 1 and size != (pages, total):
                raise RuntimeError(f"中间价翻页时总数从 {(pages, total)} 变成 {size}，请重试")
            pages, total = size
            labels = _v39_labels(data["searchlist"] if wanted else data["head"], "中间价货币对")
            if (page > 1 and labels != columns) or (wanted and set(labels) != set(wanted)):
                raise RuntimeError(f"中间价第 {page} 页的货币对是 {labels}，和请求或前一页不一致")
            columns = labels
            records.extend(batch)
            page += 1
        if len(records) != total:
            raise RuntimeError(f"中间价 {begin}~{stop} 应有 {total} 天，实际 {len(records)} 天")
        for rec in records:
            day = _v39_src_date(rec["date"])
            if not begin <= day <= stop or not isinstance(rec["values"], list) or len(rec["values"]) != len(columns):
                raise RuntimeError(f"中间价行格式改变: {str(rec)[:120]}")
            rows.extend({"date": day, "pair": pair, "rate": _v39_num(value)}
                        for pair, value in zip(columns, rec["values"]) if _v39_num(value) is not None)
    if not rows:
        raise ValueError("所给区间没有人民币中间价（非交易日或太早）")
    frame = _v39_frame(rows, "chinamoney", url).sort_values(["pair", "date"]).reset_index(drop=True)
    if frame.duplicated(["date", "pair"]).any():
        raise RuntimeError("人民币中间价同一天同一货币对出现两次")
    return frame


@_v39_contract
def shibor_rates(start, end=None):
    """上海银行间同业拆放利率 Shibor（官方，2006-10 起每个交易日 11:00 公布）：隔夜到 1 年共 8 档，单位 %。"""
    rows, url = [], CHINAMONEY_API + "cm-u-bk-shibor/ShiborHis"
    for begin, stop in _chinamoney_windows(start, end):
        data, records = _chinamoney_call("cm-u-bk-shibor/ShiborHis", {"lang": "cn", "startDate": begin, "endDate": stop},
                                      "https://www.chinamoney.com.cn/chinese/bkshibor/")
        for key in ("total", "totalCount"):                  # 现在不分页、没有这两个字段；哪天改成分页就核对
            if data.get(key) is not None and _v39_count(data[key], "Shibor 条数") != len(records):
                raise RuntimeError(f"Shibor {begin}~{stop} 应有 {data[key]} 天，实际 {len(records)} 天")
        for rec in records:
            day = _v39_src_date(rec["showDateCN"])
            if not begin <= day <= stop:
                raise RuntimeError(f"Shibor 请求 {begin}~{stop} 却返回了 {day}")
            rows.append({"date": day, **{dest: _v39_req_num(rec[src], f"Shibor {src}")
                                         for src, dest in _SHIBOR_TENORS.items()}})
    if not rows:
        raise ValueError("所给区间没有 Shibor（非交易日，或早于 2006-10-08）")
    frame = _v39_frame(rows, "chinamoney", url).sort_values("date").reset_index(drop=True)
    if frame.duplicated(["date"]).any():
        raise RuntimeError("Shibor 同一天出现两次")
    return frame
```
<!-- v311-chinamoney:end -->

```python
usd = cny_central_parity("2024-01-01", pairs=["USD/CNY"])
shibor = shibor_rates("2024-01-01")
```

---
