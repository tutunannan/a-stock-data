> 本文件 = 单文件版 SKILL.md 的 Layer 1 章节，§ 编号与原文一致；跨层 § 引用与文件的对应关系见主 SKILL.md「端点路由速查」。
> 依赖：东财端点须先执行 `references/common.md` 的共用 helper（`em_get` / `EM_SESSION` / `norm_ticker` 等）；V3.9.0 及之后新增的端点另需其中的 `V39_RETRY_SESSION`。

## Layer 1: 行情层（实时，不封IP）

> **V3.10.0 起本层重排：能用的在前，2026-09 起失效的 mootdx 行情命令移到最后（§1.7，留档）。**
> 旧编号 → 新编号：1.2→1.1 腾讯实时、1.5→1.2 腾讯 K 线、1.6→1.3 通达信盘后包、1.3→1.5 百度、1.4→1.6 新浪复权因子、1.1→1.7 mootdx；
> §1.4 腾讯逐笔为新增。CHANGELOG 与文件开头的历史版本说明里写的仍是旧编号。

### 1.1 腾讯财经 API — PE/PB/市值/换手率/涨跌停/指数/ETF

HTTP GET，GBK 编码，`~` 分隔 88 个字段，不封IP。

```python
import urllib.request

def tencent_quote(codes: list[str]) -> dict[str, dict]:
    """
    批量拉取腾讯财经实时行情。
    codes: ["688017", "300476", "002463"]
    也支持指数: ["000001", "000300", "399006"]
    也支持ETF: ["510050", "510300"]
    返回: {code: {name, price, pe_ttm, pb, mcap, ...}}
    """
    # 前缀路由：与全局 get_prefix() 一致。5x 沪ETF / 000300 等沪指数不能落到 sz（会返回空或错票）。
    SH_INDEX = {"000300", "000905", "000016", "000688", "000852", "000010"}   # 沪指数白名单
    prefixed = []
    key_of = {}          # 带前缀的查询键 → 调用方原始写法，保证结果键与入参一一对应
    for c in codes:
        low = c.lower()
        if low.startswith(("sh", "sz", "bj")):        # 显式前缀透传，解决 000001 等歧义
            p = low
        elif c.startswith("92"):                      # 北交所 920 号段须先于 9x 判断
            p = f"bj{c}"
        elif c in SH_INDEX or c.startswith(("5", "6", "9")):
            p = f"sh{c}"
        elif c.startswith(("4", "8")):
            p = f"bj{c}"
        else:
            p = f"sz{c}"
        prefixed.append(p)
        key_of[p] = c    # 显式前缀入参原样返回，裸代码返回裸代码

    url = "https://qt.gtimg.cn/q=" + ",".join(prefixed)
    req = urllib.request.Request(url)
    req.add_header("User-Agent", "Mozilla/5.0")
    resp = urllib.request.urlopen(req, timeout=10)
    data = resp.read().decode("gbk")

    result = {}
    for line in data.strip().split(";"):
        if not line.strip() or "=" not in line or '"' not in line:
            continue
        key = line.split("=")[0].split("_")[-1]
        vals = line.split('"')[1].split("~")
        if len(vals) < 53:
            continue
        # 用入参原样做键：批量里同时传 sh000001 与 sz000001 时，若都退回裸 6 位码
        # 会撞成同一个键、后者静默覆盖前者，显式前缀这个特性就白做了。
        code = key_of.get(key, key[2:])
        result[code] = {
            "name":         vals[1],
            "price":        float(vals[3]) if vals[3] else 0,
            "last_close":   float(vals[4]) if vals[4] else 0,
            "open":         float(vals[5]) if vals[5] else 0,
            "change_amt":   float(vals[31]) if vals[31] else 0,
            "change_pct":   float(vals[32]) if vals[32] else 0,
            "high":         float(vals[33]) if vals[33] else 0,
            "low":          float(vals[34]) if vals[34] else 0,
            "amount_wan":   float(vals[37]) if vals[37] else 0,
            "turnover_pct": float(vals[38]) if vals[38] else 0,
            "pe_ttm":       float(vals[39]) if vals[39] else 0,
            "amplitude_pct":float(vals[43]) if vals[43] else 0,
            # ⚠️ 44=流通市值、45=总市值（曾标反）。总股本≠流通股本时差数倍，见上方踩坑提醒二
            "float_mcap_yi":float(vals[44]) if vals[44] else 0,
            "mcap_yi":      float(vals[45]) if vals[45] else 0,
            "pb":           float(vals[46]) if vals[46] else 0,
            "limit_up":     float(vals[47]) if vals[47] else 0,
            "limit_down":   float(vals[48]) if vals[48] else 0,
            "vol_ratio":    float(vals[49]) if vals[49] else 0,
            "pe_static":    float(vals[52]) if vals[52] else 0,
        }
        # 僵尸报价检测：腾讯对「已迁移的北交所老码 / 长期停牌股」照样返回 HTTP 200 +
        # 一份定格在最后交易日的报价（成交量 0、最新价==昨收），不报任何错。
        # 直接拿去算估值会得出完全错误的结论（实测 bj832982 报 112.60，真实新码 920982 为 131.74）。
        q = result[code]
        q["is_stale"] = (q["amount_wan"] == 0 and q["price"] == q["last_close"] and q["price"] > 0)
        if q["is_stale"] and key[2:4] in ("43", "83", "87"):
            q["stale_reason"] = "北交所老号段，多数已迁至 920xxx，请按名称反查现行代码"
        elif q["is_stale"]:
            q["stale_reason"] = "成交量为 0（停牌 / 未开盘 / 废码），报价非当日真实成交"
    return result

# 用法: 个股
quotes = tencent_quote(["688017", "300476", "002463"])
for code, q in quotes.items():
    print(f"{q['name']}({code}): {q['price']}元 PE={q['pe_ttm']} PB={q['pb']} 市值={q['mcap_yi']}亿")

# 用法: 指数 — sh000001=上证指数, sh000300=沪深300, sz399006=创业板指
index_quotes = tencent_quote(["000001", "000300", "399006"])

# 用法: ETF — sh510050=上证50ETF, sh510300=沪深300ETF
etf_quotes = tencent_quote(["510050", "510300"])
```

#### 腾讯财经字段索引速查（实测校准 2026-05-03）

| 索引 | 含义 | 示例 |
|------|------|------|
| 1 | 名称 | 绿的谐波 |
| 3 | 当前价 | 224.12 |
| 4 | 昨收 | 215.01 |
| 5 | 今开 | 214.10 |
| 9-18 | 买一~买五(价+量) | |
| 19-28 | 卖一~卖五(价+量) | |
| 31 | 涨跌额 | 9.11 |
| 32 | 涨跌幅% | 4.24 |
| 33 | 最高 | 229.62 |
| 34 | 最低 | 214.10 |
| 37 | 成交额(万) | 187040 |
| 38 | 换手率% | 4.55 |
| **39** | **PE(TTM)** | 300.45 |
| **43** | **振幅%（不是PB！）** | 7.22 |
| **44** | **流通市值(亿)** | 410.88 |
| **45** | **总市值(亿)** | 410.88 |
| **46** | **PB(市净率)** | 11.51 |
| **47** | **涨停价** | 258.01 |
| **48** | **跌停价** | 172.01 |
| 49 | 量比 | 1.20 |
| **52** | **PE(静)** | 314.76 |

> **踩坑提醒一：** 网上很多教程把索引 43 写成 PB，实测是振幅%。PB 在索引 46。
>
> **踩坑提醒二（2026-07-26 修正）：** **44 是流通市值、45 才是总市值**，此前本表标反了。
> 多数股票两者相等，所以看不出来；但**总股本 ≠ 流通股本的票（科创板/次新股/有限售股）会差出数倍**。
> 实测中船特气(688146)：`f[44]=356.15亿`(流通股本 1.45亿股)、`f[45]=1300.61亿`(总股本 5.29亿股)，**差 3.65 倍**。
> 用市值做筛选时取错会把大市值公司误判成小盘股。可用 `f[45] ÷ 现价` 反推总股本核对（与东财 `f84` 一致）。
> 参考：东财 push2 的 `f116`=总市值 / `f117`=流通市值 方向与腾讯相反，实测确认无误，勿混用。

### 1.2 腾讯 K 线 — 日/周/月前后复权 + 1~60 分钟（V3.9.0 新增 · #52）

§1.7 mootdx K 线失效（#52）后的主力 K 线源。三个入口是同一后端、限流各自独立：某入口返回空或异常时冷却 120 秒、换下一个，
三个都不可用才抛错（#52 实测单入口约 600 次后返回空 JSON）。**只支持沪深**：腾讯新接口虽然能给出北交所日线，但成交额和同花顺对不上
（920982 在 2025-01-08 差 8.9%），函数遇北交所代码直接抛 `ValueError`，北交所日线用 §1.9（单只全历史）或 §1.3（某天全市场）。

> ⚠️ **别用旧接口 `fqkline/get`**（V3.11.0 及以前用的就是它）：不带日期取「最近 N 根」时，它常把缓存到上个交易日的历史和当天实时价拼成一段，多给一根；
> 前复权的最新价等于实际价、看不出来，**后复权最新一根就是错的**（2026-12-14 收盘后：宁德时代应为 414.04 给 207.84，招商银行应为 228.00 给 176.44）。
> 它的入口还会时不时返回 HTTP 501（12-14 下午是 `web.ifzq.gtimg.cn`，晚上是 `ifzq.gtimg.cn`）。新接口 `newfqkline/get` 三个入口都通；39 只沪深股票各 630 根以上、三种复权口径与旧接口的历史逐根一致（差别只有两位小数的四舍五入）。

| 参数 | 说明 |
|---|---|
| `period` | `day` / `week` / `month`：默认前复权，可 `adjust='hfq'` 或 `adjust=''`（不复权）；`m1` / `m5` / `m15` / `m30` / `m60`：只有不复权、只能取最近 ≤320 根 |
| `start` / `end` | 仅日周月可用，自动按段翻页（单段 <640 根）；不给 `start` 时取最近 `count` 根（≤640） |
| 返回列 | `code` / `adjust`（仅日周月）/ `date` / `open` / `high` / `low` / `close` / `volume` / `amount`（仅日周月，元；B 股是美元 / 港元）/ `turnover_rate_pct`（%，两位小数）；分钟线日期列名为 `datetime` |
| `volume` 单位 | **科创板（688 / 689）是股**，其余是手：沪深主板、创业板、B 股、ETF（含科创板 ETF 588）、LOF、REITs 1 手 = 100 股 / 份，可转债 1 手 = 10 张，指数也是手；日周月线、分钟线、复权与否都是这个规则 |

> ⚠️ **腾讯前复权是等差口径**（逐次减去每股分红）：茅台 2020-01-02 原始价 1130.00、腾讯 qfq 870.741，差额正是此后累计分红；
> 高分红老股早年会被减成负数（茅台 2015 年约 -117.6）。本函数遇到 ≤0 价格直接抛错。**个股长区间回测请取 `adjust=''`，
> 再用 §1.6 的比例因子复权；基金（ETF/LOF）长区间请用 §1.6 的 `hfq`（基金为等差+折算口径）**。成交额只有日周月线有（来源单位万元、两位小数，已换成元），分钟线没有，分钟成交额用 §1.9。

> ⚠️ **成交量按股对账前先看这几条**（#57，2026-10-05 对照通达信盘后包与 Baostock 实测）：
> - **整手取整**：科创板以外，日线的量是当日总股数取整到手——2020-03-11 起基本是四舍五入（实测差 −52～+50 股），更早是舍去零头（差 −99～0 股），
>   日线不会回填，周 / 月线是日线相加。分钟线**最近一个交易日**也是逐根整手，要到下一个交易日才回填成精确股数（会出现 34967.59 这样的小数手），
>   回填后当日各根合计与盘后包逐股一致；确切的回填时点没测出来。科创板的分钟量当天就是精确股数。
>   ⇒ **最近一个交易日的分钟量别拿来按股精确对账**。本函数 m1 最多 320 根（约 1.3 天），要拿整天已回填的数据用 m5 / m60（320 根约 6 / 80 个交易日）。
> - **1 分钟线**每天 241 根：09:30 那根只有开盘集合竞价（竞价没成交就没有这根），m5 及以上把竞价并进第一根。
>   13:01 那根的开盘价是上午收盘价、不是午后第一笔，用 m1 自己合成 5 分钟线时 13:05 的开盘价会和腾讯原生 m5 / Baostock 对不上。
> - **深市分钟边界**：整分那一刻（hh:mm:00）的成交，腾讯算进下一根（m1、原生 m5 都是；11:30:00 那一刻例外，留在 11:30 那根），Baostock 算进上一根，所以深市逐根量价对不上
>   （改按开始时刻分桶也拼不回来）、全天合计一致；沪市已回填的日子腾讯原生 m5 与 Baostock 5 分钟逐根一致。
> - **没有成交的分钟**：当天第一笔成交以前沪深都没有行（集合竞价没成交时连 09:30 那根也没有；09-30 抽 54 只沪深 B 股，第一笔晚于 09:30 的 43 只都从第一笔那分钟才有行）。
>   第一笔以后，沪市没有成交的分钟给一根量为 0、四个价基本都等于上一根收盘的行，不缺行；深市大多也这样，但会整根缺失
>   （09-30 抽 51 只低成交深市股，25 只共缺 64 分钟，抽查的缺失分钟逐笔里都没有成交）。按分钟格点对齐时要自己处理缺行。

<!-- v39-tencent-kline:start -->
```python
import time
from datetime import date, datetime, timedelta

# 三个入口是同一后端，但限流各自独立（#52 实测单域名约 600 次后返回空 JSON）。
TENCENT_KLINE_HOSTS = ["https://web.ifzq.gtimg.cn",
                       "https://proxy.finance.qq.com/ifzqgtimg",
                       "https://ifzq.gtimg.cn"]
_TENCENT_HOST_COOLDOWN = 120          # 某入口失败后暂停使用的秒数
_tencent_host_down_until = {}
_TENCENT_MINUTES = ("m1", "m5", "m15", "m30", "m60")
_TENCENT_SPAN_DAYS = {"day": 700, "week": 3650, "month": 18250}   # 每段 < 640 根


def _tencent_kline_call(path, param):
    """按顺序尝试三个入口；空响应或异常视为该入口被限流，冷却后换下一个。返回 (data, 实际成功的入口)。"""
    errors = []
    for host in TENCENT_KLINE_HOSTS:
        if _tencent_host_down_until.get(host, 0) > time.time():
            continue
        try:
            response = _v39_http(host + path, params={"param": param},
                                 headers={"Referer": "https://gu.qq.com/"}, timeout=(8, 20))
            payload = _v39_json(response) if response.text.strip() else {}
        except RuntimeError as exc:
            errors.append(f"{host}: {type(exc.__cause__ or exc).__name__}")
            _tencent_host_down_until[host] = time.time() + _TENCENT_HOST_COOLDOWN
            continue
        if not isinstance(payload, dict):    # 顶层变成数组 / 字符串：当作这个入口坏了，换下一个
            errors.append(f"{host}: 顶层是 {type(payload).__name__}，不是对象")
            _tencent_host_down_until[host] = time.time() + _TENCENT_HOST_COOLDOWN
            continue
        if payload.get("msg") == "param error":
            raise ValueError(f"腾讯 K 线参数错误（区间过长或代码不存在）: {param}")
        if isinstance(payload.get("data"), dict) and param.split(",")[0] in payload["data"]:
            return payload["data"], host
        errors.append(f"{host}: " + ("返回的不是这只" if payload.get("data") else "空响应"))
        _tencent_host_down_until[host] = time.time() + _TENCENT_HOST_COOLDOWN
    raise RuntimeError("腾讯 K 线三个入口均不可用（可能被限流，稍后重试）: " + "; ".join(errors))


@_v39_contract
def tencent_kline(code, period="day", adjust=None, start=None, end=None, count=320):
    """腾讯 K 线 — 日/周/月（默认前复权）与 1/5/15/30/60 分钟（不复权）。

    period: day / week / month / m1 / m5 / m15 / m30 / m60
    adjust: None=日周月默认 qfq、分钟默认不复权；可显式传 'qfq' / 'hfq' / ''（不复权）
    start/end: 仅日周月可用，'YYYY-MM-DD'；给了 start 会自动按段分页（单次最多 640 根）。
               开始有数据之后、整段一根都没有的区间列在 frame.attrs["windows_without_bars"]（多半是长期停牌或退市，要自己核对）
    count: 不给 start 时取最近 count 根；日周月 ≤ 640，分钟 ≤ 320
    成交量单位：科创板（688/689）是股，其余是手；科创板以外，最近一个交易日的分钟量是整手、下一个交易日才回填成精确股数（见 §1.2 说明）。
    日周月带 amount（元，来源精度 100 元；B 股是美元 / 港元）和 turnover_rate_pct（%）；分钟线没有成交额。
    不支持北交所：腾讯给的北交所成交额和同花顺对不上，直接抛 ValueError。
    """
    period = str(period).lower()
    if get_prefix(code) == "bj":
        raise ValueError("腾讯 K 线不支持北交所（成交额与同花顺对不上、分钟线为空）；"
                         "北交所日线请用 §1.9 ths_kline(code)，或 §1.3 tdx_daily_package(date) 按交易日取")
    symbol = get_prefix(code) + norm_ticker(code)
    if period in _TENCENT_MINUTES:
        if adjust not in (None, ""):
            raise ValueError("分钟线只有不复权数据，adjust 请留空")
        if start or end:
            raise ValueError("分钟线只能取最近 count 根，不支持 start/end")
        if not 1 <= int(count) <= 320:
            raise ValueError("分钟线 count 范围 1–320")
        data, host = _tencent_kline_call("/appstock/app/kline/mkline", f"{symbol},{period},,{int(count)}")
        node = data.get(symbol)
        if not isinstance(node, dict) or not isinstance(node.get(period), list):
            raise RuntimeError(f"腾讯分钟线 {symbol} 的返回里没有 {period} 列表，格式可能已变")
        rows, seen = [], set()
        try:
            for item in node[period]:
                stamp = datetime.strptime(item[0], "%Y%m%d%H%M")
                if stamp in seen:
                    raise RuntimeError(f"腾讯分钟线 {symbol} 同一时刻 {stamp} 出现两次，结果不可信")
                seen.add(stamp)
                rows.append({"datetime": stamp.strftime("%Y-%m-%d %H:%M"),
                             "open": _v39_req_num(item[1], "open"), "high": _v39_req_num(item[3], "high"),
                             "low": _v39_req_num(item[4], "low"), "close": _v39_req_num(item[2], "close"),
                             "volume": _v39_req_num(item[5], "volume"),
                             # 第 8 个字段是换手率「基点」，÷100 才是百分数；它不是成交额。
                             "turnover_rate_pct": _v39_num(item[7]) / 100 if len(item) > 7
                             and _v39_num(item[7]) is not None else None})
        except (ValueError, TypeError, IndexError, KeyError) as exc:      # 源格式变了（行变短 / 变成对象），不是参数错
            raise RuntimeError(f"腾讯分钟线 {symbol} 行格式改变: {exc}") from exc
        if not rows:
            raise RuntimeError(f"腾讯分钟线 {symbol} {period} 返回 0 根")
        frame = _v39_frame(rows, "tencent", host + "/appstock/app/kline/mkline")
        frame.insert(0, "code", symbol)
        return frame

    if period not in _TENCENT_SPAN_DAYS:
        raise ValueError("period 只能是 day/week/month 或 m1/m5/m15/m30/m60")
    adjust = "qfq" if adjust is None else adjust
    if adjust not in ("qfq", "hfq", ""):
        raise ValueError("adjust 只能是 'qfq' / 'hfq' / ''")
    if start:
        first = datetime.strptime(_v39_date(start), "%Y-%m-%d").date()
        last = datetime.strptime(_v39_date(end), "%Y-%m-%d").date() if end else date.today()
        if first > last:
            raise ValueError("start 不能晚于 end")
        windows, cursor = [], first
        while cursor <= last:
            stop = min(cursor + timedelta(days=_TENCENT_SPAN_DAYS[period] - 1), last)
            windows.append((cursor.isoformat(), stop.isoformat(), 640))
            cursor = stop + timedelta(days=1)
    else:
        if end:
            raise ValueError("只给 end 时请同时给 start")
        if not 1 <= int(count) <= 640:
            raise ValueError("日周月 count 范围 1–640")
        windows = [("", "", int(count))]

    by_date, used_hosts, no_bars = {}, [], []
    for s, e, n in windows:
        # 不用旧的 fqkline/get：它把缓存的历史和当天实时价拼在一起，后复权最新一根是错的
        data, host = _tencent_kline_call("/appstock/app/newfqkline/get",
                                         f"{symbol},{period},{s},{e},{n},{adjust}")
        if host not in used_hosts:
            used_hosts.append(host)
        node = data.get(symbol)
        # 有除权的标的返回 qfqday / hfqweek…；从未除权的标的（以及指数）只返回 day/week/month，
        # 此时复权价与原始价相同。只认其中一个 key 会静默丢掉另一类标的（#52 补充）。
        # 复权 key 在就只用它：它为空而 day 有数据时，拿 day 顶上就是把原始价标成复权价，直接抛错。
        # 空列表是正常的（上市前、长期停牌的区间，实测 688981 在 2019 年返回 day=[]）；
        # 连这两个 key 都没有说明返回格式变了，不能把这一段当成 0 根跳过。
        key = adjust + period
        items = node.get(key, node.get(period)) if isinstance(node, dict) else None
        if items == {"-1": {"9": "1"}}:      # 周月线的区间全在上市前时给这个占位（日线给空列表）
            items = []
        if not isinstance(items, list):
            raise RuntimeError(f"腾讯 K 线 {symbol} {s or '最近'}~{e or ''} 的返回里没有 {key} / {period}，"
                               "格式可能已变")
        if key != period and key in node and not items and node.get(period):
            raise RuntimeError(f"腾讯 K 线 {symbol} {s}~{e} 的 {key} 为空、{period} 却有数据，"
                               "不能拿原始价冒充复权价")
        latest, seen = max(by_date, default=None), None
        try:
            for item in items:
                day = seen = _v39_src_date(item[0])
                # 每行第 7 个字段是除权记录，从未除权的标的没有；有它却没给复权 key，这一段就是原始价
                if key != period and key not in node and len(item) > 6 and item[6]:
                    raise RuntimeError(f"腾讯 K 线 {symbol} {day} 有除权记录，返回里却没有 {key}，"
                                       "不能拿原始价冒充复权价")
                # 新接口只认截止日、不理起始日：从 e 往前给足 n 根，早于 s 的丢掉（一段最多约 480 个交易日，640 根够用）。
                # 晚于 e 说明拿到的是别的请求或缓存页，只按总区间过滤会把缺掉的几段静默吞掉
                if s and day > e:
                    raise RuntimeError(f"腾讯 K 线 {symbol} 请求 {s}~{e} 却返回了 {day}，结果不可信")
                if s and day < s:
                    # 带回来的上一段日子正好用来核对：上一段没收到的，说明那一段给少了
                    if day >= windows[0][0] and day not in by_date:
                        raise RuntimeError(f"腾讯 K 线 {symbol} 缺 {day}：这一天在后一段里有、在它自己那一段里没有，结果不完整")
                    continue
                if day in by_date:          # 各段互不重叠，同一天出现两次只能是源数据有问题
                    raise RuntimeError(f"腾讯 K 线 {symbol} 日期 {day} 出现两次，结果不可信")
                # 必填数值走 _v39_req_num：float() 会把 true 读成 1.0、把 'nan' 放进结果
                by_date[day] = {"date": day, "open": _v39_req_num(item[1], "open"),
                                "high": _v39_req_num(item[3], "high"), "low": _v39_req_num(item[4], "low"),
                                "close": _v39_req_num(item[2], "close"), "volume": _v39_req_num(item[5], "volume"),
                                "amount": round(_v39_req_num(item[8], "amount") * 10000, 2),        # 来源是万元
                                "turnover_rate_pct": _v39_num(item[7])}
        except (ValueError, TypeError, IndexError, KeyError) as exc:      # 源格式变了（行变短 / 变成对象），不是参数错
            raise RuntimeError(f"腾讯 K 线 {symbol} 行格式改变: {exc}") from exc
        if s and latest and max(by_date) == latest:      # 这一段一根都没有：长期停牌、退市是正常的，拿到旧页就不是
            if seen and seen != latest:
                raise RuntimeError(f"腾讯 K 线 {symbol} 请求 {s}~{e} 只给到 {seen}，比前一段还旧，结果不可信")
            no_bars.append((s, e))
    tail = [w for w in no_bars if w[0] > max(by_date)]
    if tail:      # 末尾几段都没有：停牌、退市是正常的，也可能是来源漏给。后面没有别的段能核对，按「最近 640 根」再取一次
        data, _ = _tencent_kline_call("/appstock/app/newfqkline/get", f"{symbol},{period},,,640,{adjust}")
        node = data.get(symbol)
        items = node.get(adjust + period, node.get(period)) if isinstance(node, dict) else None
        if not isinstance(items, list) or not items:
            raise RuntimeError(f"腾讯 K 线 {symbol} {tail[0][0]} 起没有数据，再取一次核对也没取到，结果可能不完整")
        try:
            missed = [d for d in (_v39_src_date(item[0]) for item in items) if tail[0][0] <= d <= tail[-1][1]]
        except (ValueError, TypeError, IndexError, KeyError) as exc:
            raise RuntimeError(f"腾讯 K 线 {symbol} 行格式改变: {exc}") from exc
        if missed:
            raise RuntimeError(f"腾讯 K 线 {symbol} 缺 {missed[0]}：分段取时没有、再取一次有，结果不完整")
    rows = [by_date[k] for k in sorted(by_date)]
    if start:
        rows = [r for r in rows if windows[0][0] <= r["date"] <= windows[-1][1]]
    if not rows:
        raise RuntimeError(f"腾讯 K 线 {symbol} {period} 在所给区间内 0 根（未上市/停牌区间/代码有误）")
    # 腾讯 qfq 是「逐次减去每股分红」的等差口径（茅台 2020-01-02：原始 1130.00，qfq 870.741，
    # 差额 259.259 正是此后累计分红），高分红股的早年价格会被减成负数（茅台 2015 年 -117.6）。
    # 负价不能拿去算收益率，直接拒绝；个股长区间请用 adjust='' 再按 §1.6 比例口径复权；基金长区间请用 §1.6 的 hfq。
    if any(min(r["open"], r["high"], r["low"], r["close"]) <= 0 for r in rows):
        raise RuntimeError(f"腾讯 {adjust or '原始'} 价格出现 ≤0（等差复权口径的副作用）；"
                           "个股请改用 adjust='' 取不复权价，再用 §1.6 sina_adjust_factor + apply_adjust 比例复权；基金长区间请用 hfq")
    # 分段请求可能落在不同入口，source_url 列出实际用到的全部入口
    frame = _v39_frame(rows, "tencent", " | ".join(h + "/appstock/app/newfqkline/get" for h in used_hosts))
    frame.insert(0, "code", symbol)
    frame.insert(1, "adjust", adjust or "none")
    frame.attrs["windows_without_bars"] = no_bars      # 开始有数据之后、整段一根都没有的区间
    return frame
```
<!-- v39-tencent-kline:end -->

```python
day = tencent_kline("600519", start="2025-01-01")            # 前复权日线，自动分段
raw = tencent_kline("600519", adjust="", count=250)            # 不复权 → 可交给 §1.6 apply_adjust
m5 = tencent_kline("300750", period="m5", count=96)           # 最近 96 根 5 分钟线
idx = tencent_kline("sh000001", period="week", count=100)     # 指数（上证指数要写 sh 前缀）
```

### 1.3 通达信官网盘后包 — 某交易日全市场日线含成交额（V3.9.0 新增 · #52）

通达信官网每天发布的增量数据包（HTTP 下载约 2.7MB），一次拿到**沪深北全部证券**当日的昨收、开高低收、成交量（股）、
成交额（元）。它走 HTTP，和 §1.7 失效的 TCP 行情命令是两条路。适合收盘后全市场截面筛选、每日落库。
二进制布局参考 [jing2uo/tdx2db](https://github.com/jing2uo/tdx2db)（MIT），已与腾讯收盘价对拍。
非交易日、或当天包还没发布（通常收盘后数小时）抛 `ValueError`，不返回空表。

<!-- v39-tdx-package:start -->
```python
import io
import math
import re
import struct
import zipfile
import zlib

TDX_PACKAGE_URL = "https://www.tdx.com.cn/products/data/data/g4day/{ymd}.zip"
# 盘后包从这一天起带北交所文件（2026-09-20 二分实测：20220505 无、20220506 有）
TDX_BJ_FIRST_DAY = "20220506"
# 每个市场有收盘价的最少行数。2026-09-20 实测 2021-08-16 ~ 2026-09-18 共 11 个包的最小值：
# 沪 16202、深 3641（2022 年以前深市大部分代码当日无价）、京 87（2022-05-06），下限取明显低于最小值的整数
TDX_MIN_PRICED = {"sh": 10000, "sz": 3000, "bj": 50}


def _tdx_parse_package(content, ymd):
    """解析通达信每日增量包：每个市场一对 .cod（代码表，150 字节/条）+ .md1（行情块，512 字节/块）。
    布局参考 jing2uo/tdx2db（MIT）的 tdx/merge.go，已用 600519/000001/920000 与腾讯收盘价对拍。"""
    archive = zipfile.ZipFile(io.BytesIO(content))
    names = set(archive.namelist())
    rows = []
    for market in ("sh", "sz", "bj"):
        cod_name, md1_name = f"{market}{ymd[2:]}.cod", f"{market}{ymd[2:]}.md1"
        if (market == "bj" and ymd < TDX_BJ_FIRST_DAY
                and cod_name not in names and md1_name not in names):
            continue            # 这天之前的包还没有北交所文件；之后缺文件按格式改变报错
        if cod_name not in names or md1_name not in names:
            raise RuntimeError(f"通达信盘后包缺少 {cod_name}/{md1_name}，格式可能已变")
        cod, md1 = archive.read(cod_name), archive.read(md1_name)
        if len(cod) % 150 or len(md1) % 512:
            raise RuntimeError(f"{market} 代码表或行情块长度不是整块，文件可能被截断")
        if len(cod) // 150 != len(md1) // 512:
            raise RuntimeError(f"{market} 代码表 {len(cod) // 150} 条、行情块 {len(md1) // 512} 块，对不上")
        before, codes, seqs = len(rows), set(), set()
        for offset in range(0, len(cod), 150):
            record = cod[offset:offset + 150]
            # 11 个真实包（2021-08 ~ 2026-09）的代码全是 6 位 ASCII 数字；用 replace 解码会把坏字节变成 '\ufffd00000' 放行
            code = record[0:6].rstrip(b"\x00 ").decode("ascii", "replace")
            seq = struct.unpack("<H", record[32:34])[0]
            if not re.fullmatch(r"[0-9]{6}", code):
                raise RuntimeError(f"通达信盘后包 {market} 代码表出现非 6 位数字代码 {code!r}，格式可能已变")
            if code in codes or seq in seqs:
                raise RuntimeError(f"通达信盘后包 {market} 代码表有重复的代码 / 行情块序号（{code!r}, seq={seq}）")
            codes.add(code)
            seqs.add(seq)
            block = md1[seq * 512:(seq + 1) * 512]
            if len(block) != 512:
                raise RuntimeError(f"{market}{code} 行情块越界（seq={seq}）")
            prev_close = struct.unpack("<d", block[4:12])[0]
            open_, high, low, close = struct.unpack("<4d", block[12:44])
            amount = struct.unpack("<d", block[72:80])[0]
            # NaN 能绕过 close <= 0 被当成有价记录计入下限；11 个真实包里没有一个非有限值
            if not all(math.isfinite(v) for v in (prev_close, open_, high, low, close, amount)):
                raise RuntimeError(f"通达信盘后包 {market}{code} 行情块出现非有限数值，文件可能已损坏")
            if close <= 0:
                continue        # 880/881 等通达信自编板块指数当日无价，整块为 0，不是证券
            volume = struct.unpack("<Q", block[56:64])[0]
            raw_name = record[40:72].split(b"\x00")[0]
            try:                # replace 会把坏字节变成「�」当成正常名称返回（11 个真实包实测零替换字符）
                name = raw_name.decode("gbk").strip()
            except UnicodeDecodeError as exc:
                raise RuntimeError(f"通达信盘后包 {market}{code} 的名称不是 GBK，文件可能已损坏") from exc
            if not name:
                raise RuntimeError(f"通达信盘后包 {market}{code} 有价格却没有名称，文件可能已损坏")
            rows.append({"date": f"{ymd[:4]}-{ymd[4:6]}-{ymd[6:]}", "market": market,
                         "code": code,
                         "name": name,
                         "prev_close": round(prev_close, 4), "open": round(open_, 4),
                         "high": round(high, 4), "low": round(low, 4),
                         "close": round(close, 4), "volume": volume,
                         "amount": round(amount, 2)})
        # 逐市场核对下限：只检查总行数会让沪深撑过门槛、北交所静默缺失
        if len(rows) - before < TDX_MIN_PRICED[market]:
            raise RuntimeError(f"通达信盘后包 {market} 市场只有 {len(rows) - before} 条有价记录"
                               f"（实测下限 {TDX_MIN_PRICED[market]}），文件可能残缺或格式已变")
    return rows


@_v39_contract
def tdx_daily_package(date):
    """通达信官网每日盘后包 — 某一交易日沪深北全部证券的日线（含成交额）。

    走 HTTP 下载（约 2.7MB），与 #52 失效的 TCP 行情命令是两条路。
    个股 volume 单位是「股」、amount 单位是「元」；指数等特殊代码的 volume 为通达信原值。
    非交易日或当日包尚未发布时官网返回 404，本函数抛 ValueError，不返回空表。
    历史包实测 2022-01-04、2023-01-03 可取，2021-01-04 已 404，未逐日验证；
    2022-05-06 之前的包没有北交所文件，只返回沪深，之后缺北交所文件会报错。
    某个市场有价记录少于 TDX_MIN_PRICED 的实测下限、代码不是 6 位数字或重复、行情块序号重复、
    代码表与行情块条数对不上、价格 / 成交额不是有限数，
    都按文件残缺抛 RuntimeError，不把部分市场当全市场返回。
    """
    ymd = _v39_date(date).replace("-", "")
    url = TDX_PACKAGE_URL.format(ymd=ymd)
    response = _v39_http(url, timeout=(10, 90), allow_status=(404,))
    if response.status_code == 404:
        raise ValueError(f"{date} 没有通达信盘后包：非交易日、当日包尚未发布（通常收盘后数小时），或早于官网保留范围（实测 2021-01-04 已没有）")
    if not response.content.startswith(b"PK"):
        raise RuntimeError("通达信盘后包不是 zip 文件，可能是错误页")
    try:
        rows = _tdx_parse_package(response.content, ymd)
    except (zipfile.BadZipFile, zlib.error, EOFError) as exc:      # 以 PK 开头但压缩包坏了 / 下载被截断
        raise RuntimeError(f"通达信盘后包 {url} 无法解压: {type(exc).__name__}: {exc}") from exc
    return _v39_frame(rows, "tdx", url)
```
<!-- v39-tdx-package:end -->

```python
snap = tdx_daily_package("2026-09-18")
print(len(snap), snap[snap.code == "600519"][["close", "volume", "amount"]])
```

### 1.4 腾讯逐笔成交 — 当日分笔明细（V3.10.0 新增 · 替代 §1.7 mootdx `transaction`）

§1.7 mootdx `transaction()` 2026-09 起返回空（#52）后的逐笔来源：腾讯行情的成交明细接口（`web.ifzq.gtimg.cn` 的 `getMingxiV2`），
一次最多 100 笔，按序号从最新一笔往前翻到第 0 笔，全天约 60 次请求、10–20 秒（复用连接；连接失败、等响应超时、429 / 5xx 自动重试）。
先执行 Prerequisites 的 V3.9.0 共用 helper。

- **只有最近一个交易日**，没有历史；覆盖沪深个股（含创业板、科创板）与 ETF。北交所、指数没有，直接抛 `ValueError`。
- 是约 3 秒一笔的**分笔**（同一时刻撮合的多笔合并成一笔），不是交易所 Level-2 逐笔委托 / 逐笔成交。
  09:25 那一笔就是开盘集合竞价的撮合结果。
- `volume` 单位「手」（科创板也是手，和 §1.2 K 线不同：科创板按股成交、这里每笔取整成手，全天累加与真实股数有误差，成交越清淡越大：09-30 实测 688981 +0.013%、688001 −0.052%，成交清淡的 688184 +0.20%、688459 −0.16%）、`amount` 单位元；`side`：B = 主动买、S = 主动卖、M = 中性（集合竞价、盘后定价多为 M）。
- 收盘后 15:05–15:30 的盘后定价（固定价格）成交也在结果里（`time` 晚于 15:00:59 的行）；实测沪深主板、创业板、科创板、ETF 都有，
  不计入腾讯行情的当日成交额。
- **腾讯后台有不止一份明细（V3.10.5，#66）：** 同一时刻的成交，有的副本记成一笔、有的拆成两笔，所以各份的笔数和序号差几笔，
  每次请求落到哪一份不固定。2026-11-27 实测 000001 两份分别是 4740 笔和 4744 笔（09:30:12 那笔 1976 手，另一份拆成 09:30:09 的 1015 手和 09:30:12 的 961 手），
  成交额合计都与行情快照相符。V3.10.4 以前用的 70 笔一页接口（`stock.gtimg.cn`）各页可能来自不同副本，页与页之间会重发几笔、又缺几笔：
  11-27 实测 000001 有 20 页各重发 4 笔、同时缺 4 笔，去掉重发后连续竞价段仍比快照少 3%。
  现在从最新一笔往前翻，只在**整秒分界**处接：接头区是已取到的第一个整秒分界起至少 5 笔、按整秒截断（分界那一秒整秒都在里面），新一批里同一段按内容（时间、价、涨跌、量、额、方向）逐笔一样、而且后面还有更晚一秒的成交才接上，
  分界之前整段用新一批那一份（同一秒里有几笔时，各份的次序、分法可能不同，不在一秒中间接）；每批的编号上限 = 接头区后面那一笔在最近一批里的编号再加 20。腾讯几份明细只把一笔拆到相邻两个时刻，分界那一秒两份一样就不会重算或漏算。
  接不上、或落到的那一份没有更早的明细，就重取（最多 5 次，仍不行抛 `RuntimeError`）。
  所以 **`seq` 是本次从 0 起重新编的号**（腾讯那一份本身缺的号照样空着），不是腾讯某一份的原始编号；两次调用的笔数可能差几笔。
- **完整性核对：** 收盘后调用时，连续竞价段（≤ 15:00:59）的成交额合计要与腾讯行情快照的当日成交额相符，差超过「笔数 + 1」元（成交额很小时用 0.1% + 1000 元，取小的）抛 `RuntimeError`
  （2026-11-27 实测 34 只：深市 ETF 每笔金额取整，差约每笔 0.03–0.07 元，如 159915 差 239 元；其余差 0–3 元。差额小于容差的缺笔看不出）。
  盘中调用拿到的是截至取数时刻的逐笔，成交额还在变，不做这项核对，也不保证完整。
- 一批里序号跳号（腾讯那一份明细本身缺笔）：连续竞价段直接抛 `RuntimeError`，稍后重试；盘后段跳过的序号（按本次的编号）记在
  `frame.attrs["missing_seq"]`，末尾缺的从序号上看不出来。
- **`frame.attrs["complete"]`**：15:31 以后调用（看取数前那次快照的时刻），再用快照的盘后成交额（下标 58 的字段，万元）核对 15:00:59 以后的各笔，
  差不超过「笔数 + 1」元算对上（每笔金额取整到元）。
  `True` = 序号连续，连续竞价段和盘后定价的金额都对上；`False` = 盘后定价有缺笔（中间缺号，或末尾缺的金额超出容差），稍后重试；
  `None` = 没有缺号，但还在盘中、不到 15:31，或快照没有这个字段，没法核对。
  末尾缺的笔金额小时看不出来：低价 ETF 一笔 1–2 手只有几十元，落在容差里仍是 `True`（09-30 的 512170 盘后 46 笔、容差 47 元，缺一笔 1 手 35 元判不出）。
  2026-11-27 实测上面 6 只的盘后各笔合计与该字段差 0–5 元。
- 开盘前（9:25 撮合前）调用可能拿不到上一交易日的逐笔；明细自带的交易日与行情快照不一致时抛 `RuntimeError`。

<!-- v310-tencent-ticks:start -->
```python
import re
import time

TENCENT_TICK_URL = "https://web.ifzq.gtimg.cn/appstock/app/dealinfo/getMingxiV2"
TENCENT_QT_URL = "https://qt.gtimg.cn/q="
_TICK_BATCH = 100                # 一次最多给 100 笔（limit 填再大也是 100）
_TICK_OVERLAP = 20               # 每批的编号上限 = 接头区后面那一笔的编号再加 20（几份明细的编号实测差 3–8 笔）
_TICK_ANCHOR = 5                 # 接头区：已取到的第一个整秒分界起至少 5 笔、按整秒截断，逐笔按序号以外的字段在新一批里比
_TICK_RETRIES = 5                # 新一批接不上（落到另一份明细、这一段几份分笔不同，或那一份前面缺了）时重取几次
_TICK_MAX_CALLS = 400            # 11-27 的明细实测最活跃的票全天约 4900 笔，一批新增约 75 笔，实测 6 只是 60–70 次
_TICK_SESSION_END = "15:00:59"   # 连续竞价 + 收盘集合竞价到此为止（科创板收盘那笔在 15:00:02），之后是盘后定价


def _tencent_qt_snapshot(symbol):
    """腾讯行情快照 → (交易日 'YYYY-MM-DD', 时刻 'HHMMSS', 当日成交额 元, 盘后定价成交额 元)。代码不存在抛 ValueError。
    盘后定价成交额是下标 58 的字段（万元、4 位小数）；字段没有或认不出时为 None，只是不做盘后核对。"""
    response = _v39_http(TENCENT_QT_URL + symbol, timeout=(5, 15), session=V39_RETRY_SESSION)
    text = response.content.decode("gbk", "replace")
    if "v_pv_none_match" in text:
        raise ValueError(f"腾讯没有 {symbol} 这个代码")
    match = re.search(rf'v_{symbol}="([^"]*)"', text)
    if not match:
        raise RuntimeError(f"腾讯行情快照 {symbol} 的返回里没有 v_{symbol} 变量，格式可能已变")
    fields = match.group(1).split("~")
    if len(fields) < 36 or not re.fullmatch(r"[0-9]{14}", fields[30]):
        raise RuntimeError(f"腾讯行情快照 {symbol} 字段数 {len(fields)} 或时间字段不对，格式可能已变")
    parts = fields[35].split("/")          # 「最新价/成交量/成交额(元)」；科创板的成交量是股、其余是手，所以只用成交额
    if len(parts) != 3:
        raise RuntimeError(f"腾讯行情快照 {symbol} 的价/量/额字段是 {fields[35]!r}，格式可能已变")
    after_hours = fields[58] if len(fields) > 58 else ""
    after_hours = round(float(after_hours) * 1e4, 2) if re.fullmatch(r"\d+(\.\d+)?", after_hours) else None
    return _v39_src_date(fields[30][:8]), fields[30][8:], _v39_req_num(parts[2], "成交额"), after_hours


def _tencent_tick_batch(symbol, cursor):
    """序号不超过 cursor 的最近 100 笔（cursor 为 None 取最新的 100 笔）→ (交易日 'YYYY-MM-DD' 或 None, 记录列表，按时间先后)。
    序号是这一批所在那份明细的编号；一批里序号必须递增、时间不倒退，跳号照实带出，由调用方处理。"""
    params = {"code": symbol, "limit": _TICK_BATCH, "direction": 1}
    if cursor is not None:
        params["id"] = cursor
    payload = _v39_json(_v39_http(TENCENT_TICK_URL, params=params, timeout=(5, 15), session=V39_RETRY_SESSION))
    if not isinstance(payload, dict) or type(payload.get("code")) is not int or payload["code"] != 0 \
            or not isinstance(payload.get("data"), dict):     # False == 0，只认整数 0
        raise RuntimeError(f"腾讯逐笔 {symbol} 返回错误或不是预期格式: {str(payload)[:120]}")
    data = payload["data"]
    items = data.get("data")
    if not isinstance(items, list) or not all(isinstance(item, str) for item in items):
        raise RuntimeError(f"腾讯逐笔 {symbol} 的 data.data 不是字符串列表，格式可能已变: {str(payload)[:120]}")
    records = []
    try:
        for item in reversed(items):        # 接口按序号从大到小给
            seq, clock, price, change, volume, amount, side = item.split("/")
            if not re.fullmatch(r"[0-9]+", seq) or not re.fullmatch(r"([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]", clock) \
                    or side not in ("B", "S", "M"):
                raise ValueError(item)
            records.append({"seq": int(seq), "time": clock, "price": _v39_req_num(price, "price"),
                            "change": _v39_req_num(change, "change"), "volume": _v39_req_num(volume, "volume"),
                            "amount": _v39_req_num(amount, "amount"), "side": side})
    except ValueError as exc:      # 字段数不对 / 序号不是整数 / 方向认不出：源格式变了，不是参数错
        raise RuntimeError(f"腾讯逐笔 {symbol} 记录格式改变: {exc}") from exc
    for a, b in zip(records, records[1:]):
        if b["seq"] <= a["seq"] or b["time"] < a["time"]:
            raise RuntimeError(f"腾讯逐笔 {symbol} 一批里序号或时间倒退（{a['seq']} {a['time']} → {b['seq']} {b['time']}），结果不可信")
    if cursor is not None and records and records[-1]["seq"] > cursor:
        raise RuntimeError(f"腾讯逐笔 {symbol} 要序号不超过 {cursor} 的明细，却给了 {records[-1]['seq']}，接口可能已变")
    return (_v39_src_date(data.get("date")) if records else None), records


def _tick_key(record):
    return (record["time"], record["price"], record["change"], record["volume"], record["amount"], record["side"])


def _tick_boundary(rows):
    """rows 里第一个整秒分界 k：rows[k] 是它那一秒的第一笔（前一笔早一秒以上）。全在同一秒里返回 None。"""
    return next((k for k in range(1, len(rows)) if rows[k]["time"] > rows[k - 1]["time"]), None)


def _tick_anchor_end(rows, k):
    """接头区 rows[k:e] 的结尾 e：从整秒分界 k 起至少 _TICK_ANCHOR 笔，再延到下一个整秒分界（rows[e] 比 rows[e-1] 晚一秒以上）。
    rows 里凑不出（k 之后的笔数不够，或都挤在一两秒里）返回 None。"""
    return next((e for e in range(k + _TICK_ANCHOR, len(rows)) if rows[e]["time"] > rows[e - 1]["time"]), None)


def _tick_junction(rows, batch):
    """更早的一批 batch 怎么接到 rows 前面 → (k, j, n)：拼出来是 batch[:j + n] + rows[k + n:]；接不上返回 None，由调用方重取。
    只在整秒分界处接：rows[k]、batch[j] 都是各自那一秒的第一笔。接头区是从这一秒起的几个整秒、至少 _TICK_ANCHOR 笔，
    两份在接头区里按序号以外的字段逐笔一模一样，而且 batch 在接头区后面还有更晚一秒的成交（接头区最后一秒在两份里都是完整的）。
    腾讯几份明细会把一笔成交拆到相邻两个时刻（#66 实测 09:30:12 那笔，另一份拆成 09:30:09 和 09:30:12 两笔），同一秒里几笔的次序也未必一样；
    分界那一秒在两份里完整相同，就没有哪笔成交被两份分到这个分界的两边，分界之前的成交合计两份一样。
    rows 在 k 之前那几笔（和 rows[0] 同一秒）换成 batch 那一份的，接头区也用 batch 那一份，下一批的编号上限就只按 batch 这一份的序号算。
    batch 里第一笔不早于这一秒的位置只有一个，不会接错地方。"""
    k = _tick_boundary(rows)
    e = _tick_anchor_end(rows, k) if k is not None else None
    if e is None:
        return None
    n = e - k
    j = next((i for i, r in enumerate(batch) if r["time"] >= rows[k]["time"]), None)
    if not j or len(batch) <= j + n or batch[j + n]["time"] <= rows[e - 1]["time"]:
        return None
    if [_tick_key(r) for r in batch[j:j + n]] != [_tick_key(r) for r in rows[k:e]]:
        return None
    return k, j, n


def _tencent_tick_day(symbol):
    """从最新一笔往前翻到第 0 笔 → (明细自带的交易日 或 None, 记录列表)。每条记录的 seq 换成本次从 0 起的编号，
    另加 _gap：与上一笔之间跳过的编号个数（那一份明细本身缺笔），由调用方按连续竞价 / 盘后分别处理。"""
    day, rows = _tencent_tick_batch(symbol, None)
    for prev, r in zip(rows, rows[1:]):
        r["_step"] = r["seq"] - prev["seq"]
    calls = 1
    # rows[:edge] 的 seq 都是最近一批的编号；rows[edge] 起是更早拿到的那一批，edge_seq 是最近一批里同一位置那一笔的编号
    edge, edge_seq = len(rows), None
    while rows and rows[0]["seq"] > 0:      # rows[0]["seq"] 是它所在那一批的编号
        k = _tick_boundary(rows)
        e = _tick_anchor_end(rows, k) if k is not None else None
        if e is None:
            raise RuntimeError(f"腾讯逐笔 {symbol} 最早一笔（{rows[0]['time']}）的序号是 {rows[0]['seq']}、不是 0，"
                               f"后面几笔凑不出 {_TICK_ANCHOR} 笔以上、按整秒截断的接头区，没法往前接")
        # 新一批要盖住接头区和后面那一笔：按最近一批的编号往后多要 _TICK_OVERLAP 笔（中间跳号也够得着）
        cursor = (edge_seq if e == edge else rows[e]["seq"]) + _TICK_OVERLAP
        saw_earlier = False
        for attempt in range(_TICK_RETRIES + 1):
            if calls >= _TICK_MAX_CALLS:
                raise RuntimeError(f"腾讯逐笔 {symbol} 请求了 {_TICK_MAX_CALLS} 次仍未取完，格式可能已变")
            time.sleep(0.1 if attempt == 0 else 0.5)
            batch_day, batch = _tencent_tick_batch(symbol, cursor)
            calls += 1
            if batch and batch_day != day:
                raise RuntimeError(f"腾讯逐笔 {symbol} 取数期间交易日从 {day} 变成 {batch_day}，请重试")
            # 落到的那一份没有比 rows[0] 更早的成交（那一份前面缺了），换一份可能有：也算接不上，重取。
            # 只有一种例外：新一批从第 0 笔起、第 0 笔和 rows[0] 同一秒（开头那一秒有几笔），拼完就到头了
            earlier = bool(batch) and (batch[0]["time"] < rows[0]["time"]
                                       or (batch[0]["seq"] == 0 and batch[0]["time"] == rows[0]["time"]))
            saw_earlier = saw_earlier or earlier
            junction = _tick_junction(rows, batch) if earlier else None
            if junction:
                break
        else:
            if not saw_earlier:
                raise RuntimeError(f"腾讯逐笔 {symbol} 最早一笔（{rows[0]['time']}）的序号是 {rows[0]['seq']}、不是 0，"
                                   f"重取 {_TICK_RETRIES} 次也没有更早的明细，前面缺了，稍后重试")
            raise RuntimeError(f"腾讯逐笔 {symbol} 在 {rows[0]['time']} 之前接不上（重取 {_TICK_RETRIES} 次，"
                               "腾讯几份明细这一段分笔不同），稍后重试")
        k, j, n = junction
        newer = batch[:j + n]          # 接头区之前整段 + 接头区，都用新一批那一份
        for prev, r in zip(newer, newer[1:]):
            r["_step"] = r["seq"] - prev["seq"]
        # rows[k + n] 的 _step 是它那一份里与接头区最后一笔的编号差，接头区内容两份一样，照用
        edge, edge_seq = j + n, batch[j + n]["seq"]
        rows = newer + rows[k + n:]
    for i, r in enumerate(rows):
        step = r.pop("_step", 1)
        r["_gap"] = step - 1
        r["seq"] = rows[i - 1]["seq"] + step if i else 0
    return day, rows


@_v39_contract
def tencent_ticks(code):
    """腾讯逐笔成交（分笔）— 最近一个交易日的全部成交明细，沪深个股与 ETF。

    一行一笔：date / code / time / seq（本次从 0 起的序号）/ price / change（较上一笔）/ volume（手）/ amount（元）/
    side（B 主动买 · S 主动卖 · M 中性）。约 3 秒一笔的分笔，不是 Level-2 逐笔。
    腾讯后台有几份明细、分笔略有不同，在整秒分界处按内容接头拼成一份，所以两次调用的笔数可能差几笔（#66）。
    北交所、指数、代码不存在、当日没有成交抛 ValueError。收盘后调用会用行情快照的当日成交额核对连续竞价段，
    对不上抛 RuntimeError；盘后定价段腾讯偶尔缺几笔：中间缺的序号在 frame.attrs["missing_seq"]，
    15:31 以后再用快照的盘后成交额核对，结果在 frame.attrs["complete"]（True 对上 / False 有缺 / None 没法核对；
    低价 ETF 一两手的小额缺笔可能看不出）。
    """
    prefix, ticker = get_prefix(code), norm_ticker(code)
    if prefix == "bj":
        raise ValueError("腾讯逐笔不支持北交所（返回空）；北交所日线见 §1.3 tdx_daily_package")
    if (prefix, ticker[:3]) in (("sh", "000"), ("sz", "399")):
        raise ValueError(f"{prefix}{ticker} 是指数，没有逐笔成交")
    symbol = prefix + ticker
    day, clock, amount_before, after_hours_before = _tencent_qt_snapshot(symbol)
    if amount_before == 0:
        raise ValueError(f"{symbol} 在 {day} 没有成交（停牌、尚未开盘或集合竞价未撮合）")
    tick_day, rows = _tencent_tick_day(symbol)
    if not rows:
        if clock < "092500":
            raise ValueError(f"{symbol} 集合竞价尚未撮合（{clock}），还没有逐笔")
        raise RuntimeError(f"{symbol} 在 {day} 成交 {amount_before:.0f} 元，腾讯逐笔却为空："
                           "开盘前腾讯可能已清空上一交易日的明细，否则是接口变了")
    if tick_day != day:
        raise RuntimeError(f"腾讯逐笔 {symbol} 的交易日是 {tick_day}，行情快照是 {day}，稍后重试")
    missing = []
    for prev, r in zip(rows, rows[1:]):
        if r["time"] < prev["time"]:
            raise RuntimeError(f"腾讯逐笔 {symbol} 接头处时间倒退（{prev['time']} → {r['time']}），结果不可信")
        if r["_gap"]:
            if r["time"] <= _TICK_SESSION_END:
                raise RuntimeError(f"腾讯逐笔 {symbol} 缺序号 {prev['seq'] + 1}–{r['seq'] - 1}（{r['time']} 之前），"
                                   "腾讯明细不完整，稍后重试")
            missing.extend(range(prev["seq"] + 1, r["seq"]))
    for r in rows:
        del r["_gap"]
    day_after, clock_after, amount_after, after_hours_after = _tencent_qt_snapshot(symbol)
    if day_after != day:
        raise RuntimeError(f"取数期间交易日从 {day} 变成 {day_after}，请重试")
    session_amounts = [r["amount"] for r in rows if r["time"] <= _TICK_SESSION_END]
    session = sum(session_amounts)
    # 两次快照成交额相同说明取数期间没有新成交（收盘后 / 午休 / 停牌），此时连续竞价段逐笔合计应与当日成交额相符。
    # 每笔金额取整到元，差不超过笔数 + 1 元（11-27 实测 34 只：深市 ETF 每笔差 0.03–0.07 元，其余全天差 0–3 元）；
    # 成交额很小时用原来的 0.1% + 1000 元，取小的那个。接头哪里多算、少算一两笔，金额一般远超这个容差，会在这里报出来
    tolerance = min(len(session_amounts) + 1, amount_before * 0.001 + 1000)
    if amount_after == amount_before and abs(session - amount_before) > tolerance:
        raise RuntimeError(f"腾讯逐笔 {symbol} 连续竞价段成交额 {session:.0f} 元，与行情快照 {amount_before:.0f} 元对不上，"
                           "逐笔可能不全")
    # 盘后定价 15:30 结束（深市最后一笔可能正好在 15:30:00）。取数前的快照已在 15:31 以后、两次快照一致时，
    # 15:00:59 以后各笔成交额合计应等于快照的盘后成交额（每笔取整到元，差不超过笔数 + 1 元）；
    # 中间缺号、末尾缺笔都会对不上，但末尾缺的金额小于容差（低价 ETF 一两手）时看不出。盘中 / 15:31 前没法核对，记 None。
    after_hours = [r["amount"] for r in rows if r["time"] > _TICK_SESSION_END]
    complete = None
    if missing:
        complete = False
    elif (amount_after == amount_before and after_hours_before is not None
          and after_hours_after == after_hours_before and clock >= "153100"):
        complete = abs(sum(after_hours) - after_hours_before) <= len(after_hours) + 1
    frame = _v39_frame(rows, "tencent", f"{TENCENT_TICK_URL}?code={symbol}",
                       ["time", "seq", "price", "change", "volume", "amount", "side"])
    frame.insert(0, "date", day)
    frame.insert(1, "code", symbol)
    frame.attrs["missing_seq"] = missing
    frame.attrs["complete"] = complete
    return frame
```
<!-- v310-tencent-ticks:end -->

```python
ticks = tencent_ticks("000001")                     # 平安银行最近一个交易日全部分笔
ticks.attrs["complete"]                             # 15:31 以后：True 对上 / False 盘后有缺笔；盘中为 None
auction = ticks[ticks.time < "09:30:00"]            # 开盘集合竞价撮合那一笔（科创板在 09:25:0x）
buy = ticks.loc[ticks.side == "B", "amount"].sum()  # 主动买入额
etf = tencent_ticks("510300")                       # ETF 同样可用
```

### 1.5 百度股市通 K线 — 带MA5/MA10/MA20（V3.0 新增）

**核心价值：** 返回时自带均线数据，无需本地计算。

```python
import requests

def baidu_kline_with_ma(code: str, start_time: str = "") -> dict:
    """百度股市通K线 — 独有能力: 返回时自带 ma5/ma10/ma20 均价"""
    url = "https://finance.pae.baidu.com/selfselect/getstockquotation"
    params = {
        "all": "1", "isIndex": "false", "isBk": "false", "isBlock": "false",
        "isFutures": "false", "isStock": "true", "newFormat": "1",
        "group": "quotation_kline_ab", "finClientType": "pc",
        "code": code, "start_time": start_time, "ktype": "1",
    }
    headers = {
        "User-Agent": "Mozilla/5.0",
        "Accept": "application/vnd.finance-web.v1+json",
        "Origin": "https://gushitong.baidu.com",
        "Referer": "https://gushitong.baidu.com/",
    }
    r = requests.get(url, params=params, headers=headers, timeout=10)
    d = r.json()
    result = d.get("Result", {})
    md = result.get("newMarketData", {})
    keys = md.get("keys", [])  # includes: ma5avgprice, ma10avgprice, ma20avgprice
    rows = md.get("marketData", "").split(";")
    return {"keys": keys, "rows": rows}

# 用法
data = baidu_kline_with_ma("600519")
print("字段:", data["keys"][:10])
print("最近5根K线:", data["rows"][-5:])
# keys 包含: time, open, close, high, low, volume, amount, ma5avgprice, ma10avgprice, ma20avgprice 等
```

### 1.6 新浪复权因子 — qfq / hfq（V3.7.0 新增）

**核心价值：** §1.7 `tdx_client().bars()`、§1.2 `tencent_kline(adjust='')`、§1.3 `tdx_daily_package()` 返回的是**不复权**数据，跨除权日直接比价必然出错。
本端点给出复权因子序列，一次 HTTP、约 1.8KB、零鉴权。

个股使用 `f` 比例因子。基金（ETF/LOF）使用 `s`（累计份额折算比例）和 `u`（累计每份分红）的等差+折算口径：
qfq 为 `raw / s - u`，hfq 为 `(raw + u) * s`；本次基金样例在 0.001 容差内与腾讯复权收盘价一致。

```python
import json
import re

import requests


def sina_adjust_factor(code: str, kind: str = "qfq") -> list:
    """新浪复权因子序列 — kind='qfq'(前复权) | 'hfq'(后复权)，按日期倒序（最新在前）

    个股返回 date/factor；基金（ETF/LOF）另含 split/dividend，对应 s/u 等差+折算口径。
    """
    if kind not in ("qfq", "hfq"):
        raise ValueError(f"kind 只能是 'qfq' 或 'hfq'，收到 {kind!r}")
    # 数字位用 norm_ticker() 剥掉前后缀（否则 "sz000016" 会拼成 "szsz000016" ——
    # zfill(6) 对 8 字符输入不做任何事）。
    raw = str(code).strip()
    digits = norm_ticker(raw)
    # 市场：**显式写法优先**——前缀或 `.SH` 后缀直接采信（V3.7.1 起 get_prefix() 也认后缀，
    # 本地显式匹配保留，语义不变）。都没写显式市场时，才用 get_prefix() 按号段推断
    # （它已处理 92 必须先于 9x）。
    m = re.match(r"^(sh|sz|bj)", raw, re.I) or re.search(r"\.(sh|sz|bj|xshg|xshe)$", raw, re.I)
    prefix = {"xshg": "sh", "xshe": "sz"}.get(m.group(1).lower(), m.group(1).lower()) if m else get_prefix(digits)
    symbol = f"{prefix}{digits}"
    url = f"https://finance.sina.com.cn/realstock/company/{symbol}/{kind}.js"
    r = requests.get(url, headers={"User-Agent": "Mozilla/5.0",
                                   "Referer": "https://finance.sina.com.cn/"}, timeout=10)
    r.raise_for_status()
    # 🔴 响应形如 `var sh600519qfq={...}` 且**末尾挂着 /* base64 */ 注释块**，
    #    不能用 $ 锚定正则。从第一个 { 起用 raw_decode，让解析器自己在 JSON 结束处停下。
    text = r.text
    brace = text.find("{")
    if brace < 0:
        raise RuntimeError(f"新浪复权因子响应无 JSON（{symbol}/{kind}）: {text[:120]}")
    try:
        data, _ = json.JSONDecoder().raw_decode(text[brace:])
    except json.JSONDecodeError as e:
        raise RuntimeError(f"新浪复权因子 JSON 解析失败（{symbol}/{kind}）: {e}") from e
    rows = []
    for it in data.get("data", []):
        row = {"date": it["d"], "factor": float(it["f"])}
        if "s" in it or "u" in it:
            try:
                row.update(split=float(it["s"]), dividend=float(it["u"]))
            except (KeyError, TypeError, ValueError) as e:
                raise RuntimeError(f"新浪基金复权因子 s/u 格式异常（{symbol}/{kind}）: {e}") from e
        rows.append(row)
    return rows


def apply_adjust(bars, factors: list, kind: str = "qfq",
                 price_keys=("open", "high", "low", "close")):
    """把复权因子套到不复权 K 线上。

    `bars` 接受两种形态：
      - **§1.7 `tdx_client().bars()` 的 DataFrame**（日期列名是 `datetime`）或 §1.2 `tencent_kline(adjust='')` 的 DataFrame（`date` 列）→ 返回 DataFrame
      - list[dict]（需含 `date` 键）→ 返回 list[dict]

    🔴 **qfq 与 hfq 的运算方向相反，必须传对 kind**：
      - `qfq`（前复权）因子是**除数**：`前复权价 = 不复权价 ÷ factor`
      - `hfq`（后复权）因子是**乘数**：`后复权价 = 不复权价 × factor`
    传错方向不会报错，只会把历史价格放大/缩小几倍（见下方实测对照表）。

    基金（ETF/LOF）每行带 split/dividend，走 s/u 等差+折算口径：
      - qfq：`v / split - dividend`；hfq：`(v + dividend) * split`
    输出保留 4 位小数，另记 adj_split/adj_dividend；基金 qfq 舍入后非正价抛错，长区间改用 hfq。

    因子表是「生效日 → 因子」的阶梯，每根 K 线取**不晚于它**的最近一个因子。
    K 线和因子日期支持 YYYY-MM-DD 开头（后面可带时分）或 8 位 YYYYMMDD，统一按交易日比较；
    其他写法、无效日期或缺 date 键时报 ValueError，写明是 K 线还是因子、第几行（按位置从 0 数）。
    """
    import re
    from datetime import date

    def trading_day(value, where):
        # 直接比较字符串会让 20220112 排在 2022-01-14 之后，错用未来因子。
        # 只认两种写法，且只把 10 位日期交给 fromisoformat：Python 3.11 起它还收
        # 20220112xx、2024W271 这类写法（3.9 不收），同一份数据换版本结果会不一样。
        text = str(value).strip()
        if re.fullmatch(r"[0-9]{8}", text):
            text = f"{text[:4]}-{text[4:6]}-{text[6:]}"
        elif re.match(r"[0-9]{4}-[0-9]{2}-[0-9]{2}", text):
            text = text[:10]          # 后面带什么时分写法都照旧认
        else:
            text = None
        if text is not None:
            try:
                return date.fromisoformat(text).isoformat()
            except ValueError:
                pass
        raise ValueError(f"{where}的日期无效：{value!r}；只支持 YYYY-MM-DD 开头或 8 位 YYYYMMDD")

    if kind not in ("qfq", "hfq"):
        raise ValueError(f"kind 只能是 'qfq' 或 'hfq'，收到 {kind!r}")
    # 🔴 因子为空时绝不能「原样返回」—— 那会把不复权价当成复权价交出去，
    #    调用方拿到的数字看着正常却是错的（新浪对不支持的标的就返回空 data）。
    if not factors:
        raise ValueError(
            "复权因子列表为空，无法复权。请先确认 sina_adjust_factor() 是否取到数据"
            "（新浪对不支持的标的会返回空 data），不要用未复权价继续计算。"
        )

    fund_mode = all("split" in f and "dividend" in f for f in factors)
    if not fund_mode and any("split" in f or "dividend" in f for f in factors):
        raise RuntimeError("复权因子表口径混杂：基金每行必须同时含 split/dividend")
    if fund_mode:
        for f in factors:
            if f["split"] <= 0 or f["factor"] != 1:
                raise RuntimeError("基金复权因子异常：split 必须 >0，factor 必须为 1")

    is_df = hasattr(bars, "columns") and hasattr(bars, "to_dict")
    if is_df:
        # mootdx bars() 的日期列叫 datetime，且可能带时分秒，统一截成 YYYY-MM-DD
        date_col = next((c for c in ("date", "datetime") if c in bars.columns), None)
        if date_col is None:
            raise ValueError(f"DataFrame 需含 date 或 datetime 列，实际列={list(bars.columns)}")
        rows = bars.to_dict("records")
    else:
        date_col = "date"
        rows = [dict(b) for b in bars]
    for n, r in enumerate(rows):
        if date_col not in r:
            raise ValueError(f"K 线第 {n} 行缺 'date' 键，实际键={sorted(r)}")
        r["date"] = trading_day(r[date_col], f"K 线第 {n} 行")

    fac = []
    for n, f in enumerate(factors):
        if "date" not in f:
            raise ValueError(f"复权因子第 {n} 条缺 'date' 键，实际键={sorted(f)}")
        fac.append(dict(f, date=trading_day(f["date"], f"复权因子第 {n} 条")))
    fac.sort(key=lambda f: f["date"])
    order = sorted(range(len(rows)), key=lambda n: rows[n]["date"])
    out, i, cur = [], 0, None
    for n in order:
        bar = rows[n]
        while i < len(fac) and fac[i]["date"] <= bar["date"]:
            cur = fac[i] if fund_mode else fac[i]["factor"]
            i += 1
        # 🔴 早于最早因子日的 K 线不能原样放行 —— 那会让一份结果里混着「已复权」和
        #    「未复权」两种价格且无从分辨。新浪的因子表通常带 1900-01-01 哨兵
        #    （实测 600519/000001/300750/688981/000004/601398 六只均是），
        #    真出现未覆盖行，说明因子表异常，必须显式失败。
        if cur is None:
            raise RuntimeError(
                f"K 线日期 {bar['date']} 早于因子序列最早日 {fac[0]['date']}，"
                "无法复权；不返回未复权价以免与已复权行混淆。"
            )
        factor = cur["factor"] if fund_mode else cur
        if factor == 0:
            raise RuntimeError(f"复权因子为 0（{bar['date']}），无法换算")
        nb = dict(bar)
        for k in price_keys:
            if k in nb and nb[k] is not None:
                v = float(nb[k])
                if fund_mode:
                    v = v / cur["split"] - cur["dividend"] if kind == "qfq" else (v + cur["dividend"]) * cur["split"]
                    nb[k] = round(v, 4)
                    if kind == "qfq" and nb[k] <= 0:
                        raise RuntimeError(f"基金前复权价格 ≤0（{bar['date']}/{k}），长区间请改用 hfq")
                else:
                    nb[k] = round(v / factor if kind == "qfq" else v * factor, 4)
        nb["adj_factor"] = factor
        if fund_mode:
            nb.update(adj_split=cur["split"], adj_dividend=cur["dividend"])
        out.append(nb)
    if is_df:
        import pandas as pd
        res = pd.DataFrame(out)
        # mootdx 的 bars() 带 DatetimeIndex，重建 DataFrame 会退化成 RangeIndex，
        # 下游按时间切片 / resample / 时间对齐 join 都会失效。按排序后的顺序还原索引。
        if getattr(bars, "index", None) is not None and not isinstance(
            bars.index, pd.RangeIndex
        ):
            res.index = bars.index[order]
            res.index.name = bars.index.name
        return res
    return out


# 用法
qfq = sina_adjust_factor("600519", "qfq")
hfq = sina_adjust_factor("600519", "hfq")
print(len(qfq), "条 | 最新", qfq[0], "| 最早", qfq[-1])
# 实测 2026-08-19：33 条
#   qfq 最新 {'date': '2026-06-26', 'factor': 1.0}          ← 前复权以最新为基准
#   hfq 最早 {'date': '1900-01-01', 'factor': 1.0}          ← 后复权以最早为基准

bars = [{"date": "2015-01-05", "close": 202.52}]         # 茅台当日不复权收盘价
print(apply_adjust(bars, qfq, kind="qfq"))                # → 143.46（前复权，除法）
print(apply_adjust(bars, hfq, kind="hfq"))                # → 1274.28（后复权，乘法）
```

**方向实测对照（2026-08-19，以 baostock `adjustflag` 为基准交叉验证）**

| 日期 | 不复权 | baostock 前复权 | `raw × qfq` | `raw ÷ qfq` |
|------|--------|----------------|-------------|-------------|
| 2015-01-05 | 202.52 | **143.46** | 285.90 ❌ | **143.46** ✅ |
| 2026-08-14 | 1341.99 | 1341.99 | 1341.99 ✅ | 1341.99 ✅ |

> `qfq` 因子恒 ≥ 1 且越往历史越大，**乘上去会把历史价格放大**，必须做除法。
> 基金（ETF/LOF）请使用上面的 s/u 公式；本段比例因子及下方 baostock 基准对照适用于个股。
> 2026 那行两种算法都对，是因为最新日因子恰为 1.0 —— **只用最近日期做验证会漏掉这个 bug**。
>
> ⚠️ **hfq 的基准与 baostock 不同**：新浪 `raw × hfq` 与 baostock 后复权价差一个**恒定倍数**
> （实测 1.1582，2015 与 2026 两点一致）。后复权序列整体缩放不影响收益率与形态，
> 但**不要把新浪后复权价与其它源的后复权价直接比数值**。

> ⚠️ **北交所无复权因子**：实测 `bj920982` 返回 **404**（新浪未提供北交所的 qfq/hfq 文件），
> 本函数会抛 `HTTPError`。北交所标的请改用 §1.3 通达信盘后包的不复权日线，并自行按分红送转推导。
>
> **自检口径（实测 2026-08-19 校准）：**
> - `qfq` 序列**最新**一条因子恒为 `1.0`；`hfq` 序列**最早**一条恒为 `1.0`。
> - 同一日期上 **`qfq(d) × hfq(d)` 恒等于一个常数**（该标的全期总复权系数，茅台实测 `8.882513`）。
>   ⚠️ 两者**不是倒数**（乘积不为 1），比值 `hfq/qfq` 也**不恒定**（茅台 33 个日期有 32 种取值）——
>   两个基准不同的归一化序列，只有乘积守恒。
> 不满足以上任一条，说明响应被截断或标的代码写错。

> **基金分支自检（fixtures 采集于 2026-11-03，离线核对）：**
> 4 组样例均满足 qfq 最新一行 `split=1、dividend=0`，hfq 最早一行（1900 哨兵）也为 `split=1、dividend=0`。
>   同日 `qfq.dividend + hfq.dividend` 在各样例全期恒定（依次为 `5.3905、0、0.4062、0`）；
>   `qfq.split × hfq.split` 也在浮点容差内恒定（依次为 `1、5、约 0.4245239277782239、1`，最大极差约 `4e-17`）。
>   上述顺序为债券 ETF 示例、份额折算示例、分红及折算示例、无分红示例；这是 fixtures 上的结论，非所有标的的保证。
> - 基金 `f` 全为 `1` 是正常状态，必须继续读取 `s/u`；已知有分红或折算的基金 **`f` 全为 `1` 且没有 `s/u`** 才是可疑状态。
>   只有 1900 哨兵且 `s=1、u=0` 的无事件基金可正常原价换算。自检异常时应核对响应完整性和标的代码。

### 1.7 mootdx — K线 + 五档盘口 + 逐笔成交（⚠️ 2026-09 起行情命令失效，留档）

TCP 二进制协议，连通达信服务器(7709)，无需注册，不封IP。

> **⚠️ 2026-09 起本节普遍取不到数（#52）：** 通达信公开服务器 TCP 仍可达，但 `bars` / `quotes` / `transaction`
> 返回 0 行（2026-09-20 逐台实测内置 10 台，全部如此）；`tdx_client()` 会在约 1 分钟测速后抛出带指引的 RuntimeError。
> 替代：**K 线 → §1.2 `tencent_kline()`**（沪深日周月前/后复权 + 1~60 分钟）或 **§1.3 `tdx_daily_package()`**（沪深北全市场某日含成交额）或 **§1.9 `ths_kline()`**（单只全历史，含北交所）；
> **实时价 / 五档 → §1.1 腾讯**；**逐笔 → §1.4 `tencent_ticks()`**（只有当日）。财务与 F10（§6.1 / §6.2 / §7.2）不受影响。以下代码保留，服务器恢复后可照常使用。

```python
from mootdx.quotes import Quotes

client = tdx_client()  # 见 Prerequisites 的 tdx_client() helper（规避 0.11.x BESTIP bug；等价 Quotes.factory(market='std')）

# === K线数据 ===
# ⚠️ 参数名是 frequency（不是 category！传 category 会被 **kwargs 静默吞掉，
#    永远退化成默认 frequency=9 日线，拿不到分钟数据）。
# mootdx 0.11.7 实测频率值表：
#   0=5分钟  1=15分钟  2=30分钟  3=60分钟(1小时)  4=日线  5=周线  6=月线
#   8=1分钟  9=日线(默认)  10=季线  11=年线        （7=1分钟除权口径,少用）
klines = client.bars(symbol='688017', frequency=9, offset=10)    # 日线
min1   = client.bars(symbol='688017', frequency=8, offset=240)   # 1分钟（一个交易日≈240根）
min5   = client.bars(symbol='688017', frequency=0, offset=48)    # 5分钟
# 返回: open, close, high, low, vol, amount, datetime
# ⚠️ 复权：bars 返回【不复权】原始价（通达信原始数据，无 adjust 参数）。
#    跨除权除息日做估值/回测前需自行复权，或改用带前复权的日K数据源（腾讯财经）。

# === 实时报价 ===
quotes = client.quotes(symbol=['688017', '300476'])
# 返回 46 个字段:
#   price(现价), open, high, low, last_close(昨收)
#   bid1~bid5, ask1~ask5, bid_vol1~bid_vol5, ask_vol1~ask_vol5
#   vol(成交量), amount(成交额), servertime

# === 逐笔成交（非交易时间返回空）===
trades = client.transaction(symbol='688017', date='20260502')
# 返回: time, price, vol, num, buyorsell(0买/1卖/2中性)
```

**mootdx 不提供 PE / PB / 市值 / 换手率 / 涨跌停价** — 这些走腾讯财经。

### 1.8 腾讯全市场快照 — 沪深北全部 A 股一次取齐（V3.11.0 新增）

选股、算涨跌家数、按估值 / 市值 / 换手过滤全市场时用这一个，不用逐只查、也不用碰东财 `clist`（09-22 起成片 502）。
约 35 页（相邻两页有重叠，盘中名次变动也不漏）、7~10 秒取齐 5,580 只左右；零鉴权，和 §1.1 是同一家。`board`：`all` / `kcb` 科创板 / `cyb` 创业板 / `bj` 北交所。

| 列 | 单位 / 含义 |
|---|---|
| `price` `change` `change_pct` `amplitude_pct` | 元、元、%、% |
| `volume_lot` `amount_wan` | **手（所有板块统一 1 手 = 100 股）**、万元 |
| `turnover_pct` `volume_ratio` `pe_ttm` `pb` | 换手率 %、量比、滚动市盈率（亏损为负）、市净率 |
| `mcap_yi` `float_mcap_yi` | 总市值、流通市值，亿元 |
| `main_net_wan` | 当日主力净流入，万元（腾讯口径，见备用源 `fund_flow_tencent()`）；北交所没有，为 None |
| `chg_5d/10d/20d/60d/52w/ytd_pct` | 各区间涨跌幅 % |
| `suspended` | True = 停牌（价格是停牌前的） |

> 2026-12-14 收盘后实测：5,582 只（沪 2,318、深 2,905、京 359），与当天通达信盘后包逐只比对，5,578 只有成交的收盘价全部一致、
> 成交量差 ≤50 股（取整到手）、成交额差 ≤0.5 万元（取整到万元）。

<!-- v311-market-snapshot:start -->
```python
TENCENT_RANK_BASE = "https://proxy.finance.qq.com/cgi/cgi-bin/rank"
# 科创板自己的榜单按股、元给量额（全市场榜单是手、万元，差 100 倍和 1 万倍），创业板自己的榜单每页不到 100 只，
# 所以这两个都扫全市场再按 stock_type 筛
TENCENT_SNAPSHOT_BOARDS = {"all": ("aStock", None), "kcb": ("aStock", "GP-A-KCB"), "cyb": ("aStock", "GP-A-CYB"),
                           "bj": ("bjs", None)}
_TENCENT_SNAPSHOT_NUMS = {                    # 输出列 → 来源字段
    "price": "zxj", "change": "zd", "change_pct": "zdf", "volume_lot": "volume", "amount_wan": "turnover",
    "turnover_pct": "hsl", "volume_ratio": "lb", "amplitude_pct": "zf", "pe_ttm": "pe_ttm", "pb": "pn",
    "mcap_yi": "zsz", "float_mcap_yi": "ltsz", "main_net_wan": "zljlr", "chg_5d_pct": "zdf_d5",
    "chg_10d_pct": "zdf_d10", "chg_20d_pct": "zdf_d20", "chg_60d_pct": "zdf_d60",
    "chg_52w_pct": "zdf_w52", "chg_ytd_pct": "zdf_y"}


def _tencent_rank_page(path, params, what):
    """腾讯榜单的一页：返回 (总数, 行列表)。"""
    response = _v39_http(f"{TENCENT_RANK_BASE}/{path}", params=params,
                         headers={"Referer": "https://stockapp.finance.qq.com/"},
                         timeout=(8, 20), session=V39_RETRY_SESSION)
    payload = _v39_json(response)
    data = payload.get("data") if isinstance(payload, dict) else None
    if not isinstance(data, dict) or payload.get("code") != 0:
        raise RuntimeError(f"腾讯{what}返回错误: {str(payload)[:160]}")
    return _v39_count(data.get("total"), f"腾讯{what}总数"), _v39_rows(data.get("rank_list"), f"腾讯{what}")


def _tencent_rank_all(path, params, size, what):
    """翻完一整张榜单 → {代码: 行}。来源只能按价格这类会变的列排序，盘中名次会挪动，所以相邻两页重叠五分之一、按代码去重；
    每一遍单独算，只有一遍之内就取齐（条数 = 来源总数，且总数中途没变）才算数，最多扫 4 遍。拿不齐抛 RuntimeError。"""
    for _ in range(4):
        found, total, offset = {}, None, 0
        while total is None or offset < total:
            count, batch = _tencent_rank_page(path, {**params, "direct": "down", "offset": offset, "count": size}, what)
            if count == 0:
                raise RuntimeError(f"腾讯{what}返回 0 条")
            if not batch or (total is not None and count != total):
                break
            total = count
            found.update({rec["code"]: rec for rec in batch})
            offset += len(batch) if offset + len(batch) >= total else max(1, len(batch) * 4 // 5)
        else:
            if len(found) == total:
                return found
    raise RuntimeError(f"腾讯{what}扫了 4 遍仍不完整（来源总数 {total}，拿到 {len(found)} 条），请稍后再试")


@_v39_contract
def market_snapshot(board="all"):
    """全市场实时快照（腾讯）：一次拿全沪深北 A 股的价、涨跌幅、估值、市值、换手、主力净流入。

    board: 'all' 沪深北全部 A 股 / 'kcb' 科创板 / 'cyb' 创业板 / 'bj' 北交所。
    单位：volume_lot 是手（所有板块统一 1 手 = 100 股，科创板也已折成手），amount_wan / main_net_wan 是万元，
    mcap_yi / float_mcap_yi 是亿元，*_pct 是百分数。suspended=True 为停牌。北交所没有主力净流入（None）。
    盘中按价格排序翻页时名次会变，同一只可能出现两次、另一只被挤掉；本函数让相邻两页重叠、按代码去重，
    一遍之内取齐了才返回，不拿上一遍的旧价补缺，所以各行的取价时刻最多差十来秒。
    """
    if board not in TENCENT_SNAPSHOT_BOARDS:
        raise ValueError("board 只能是 " + " / ".join(TENCENT_SNAPSHOT_BOARDS))
    source_board, only = TENCENT_SNAPSHOT_BOARDS[board]
    found = _tencent_rank_all("hs/getBoardRankList", {
        "_appver": "11.17.0", "board_code": source_board, "sort_type": "price"}, 200, "全市场榜单")
    rows = []
    for symbol in sorted(found):
        rec = found[symbol]
        if only and rec["stock_type"] != only:
            continue
        if not re.fullmatch(r"(sh|sz|bj)[0-9]{6}", symbol):
            raise RuntimeError(f"腾讯全市场榜单出现无法识别的代码 {symbol!r}")
        row = {"code": symbol, "name": str(rec["name"]).strip(), "suspended": rec["state"] == "S"}
        row.update({dest: _v39_num(rec[src]) for dest, src in _TENCENT_SNAPSHOT_NUMS.items()})
        if symbol.startswith("bj"):
            row["main_net_wan"] = None                      # 腾讯不算北交所资金流，来源恒填 0，不能当成「净流入为零」
        rows.append(row)
    if not rows:
        raise RuntimeError(f"腾讯全市场榜单里没有 {board} 的股票，来源分类可能已变")
    return _v39_frame(rows, "tencent", TENCENT_RANK_BASE + "/hs/getBoardRankList")
```
<!-- v311-market-snapshot:end -->

```python
snap = market_snapshot()                                     # 全市场
up, down = (snap.change_pct > 0).sum(), (snap.change_pct < 0).sum()      # 涨跌家数
cheap = snap[(snap.pe_ttm > 0) & (snap.pe_ttm < 15) & (snap.mcap_yi > 100) & ~snap.suspended]
```

### 1.9 同花顺 K 线 — 含北交所、指数、ETF、可转债，带成交额（V3.11.0 新增）

§1.2 腾讯 K 线之外的第二条主路，补它的三个缺口：**北交所**、**分钟线的成交额**（腾讯没有）、
**更长的分钟线**（腾讯最多 320 根）。零鉴权，一次请求拿全历史，不用分段。成交量统一是股，不用区分科创板。

| 品种 | 写法 | 实测（2026-12-14） |
|---|---|---|
| 沪深个股（含科创 / 创业 / B 股） | `600519` `688981` `sz000001` `900901` | 茅台 6,063 根（2001-08-27 起）；科创板 688981 与上交所官方逐根一致，老股早年有出入（见下） |
| 北交所 | `920982` | 日线带成交额 |
| ETF / LOF / REITs | `510300` `159915` `508000` | 510300 共 3,536 根，与官方逐根一致 |
| 可转债 | `123107` `113052` | 量是张；沪市的写 6 位数字，别加 `sh` 前缀 |
| 沪深指数 | `sh000001` `sh000300` `399006` | 沪市指数必须写 `sh` 前缀，裸 `000001` 是平安银行；北证 50 没有 |

| `period` | 能取多远 |
|---|---|
| `day` / `week` / `month` | 全历史；本周、本月没走完的那根日期是最近一个交易日 |
| `m1` | 约近两个月（11,568 根） |
| `m5` / `m15` / `m30` / `m60` | 稳定能取约近 10 个月（2026-02 起）；更早的看碰到哪台服务器，给少了会报错，可重试（实测到过 2024-01） |

> - 前复权与腾讯同为**等差口径**，高分红老股早年会变成负数（茅台 2015 年约 -117.7），遇到 ≤0 直接报错；长区间请取不复权 + §1.6 比例因子。
> - 来源的量额只给约 8 位有效数字：510300 某天 877,367,553 股给成 877,367,550，要精确到股用 `sse_daily_kline()`。
> - 早年数据各家有出入：平安银行 8,531 个共同交易日里收盘价 332 天与上交所行情站不同，集中在 1991 年前后；茅台 6,063 天里 6 天收盘差 1~8 分钱、56 天成交额不同。
> - 5 分钟线与腾讯 96 根比对：收盘全同，开 / 高 / 低有十来根差几分钱（每根归哪几笔的划法不同），别拿两家的分钟线混着拼。
> - `m1` 当天第一根是 09:30 集合竞价，量可能为 0。

<!-- v311-ths-kline:start -->
```python
import json
import time
from datetime import datetime, timedelta, timezone

THS_KLINE_URL = "https://quota-h.10jqka.com.cn/fuyao/common_hq_aggr/quote/v1/single_kline"
_THS_PERIODS = {"day": "day_1", "week": "week_1", "month": "month_1", "m1": "min_1", "m5": "min_5",
                "m15": "min_15", "m30": "min_30", "m60": "min_60"}
_THS_ADJUST = {"": "actual", "qfq": "forward", "hfq": "backward"}
_BEIJING = timezone(timedelta(hours=8))


def _ths_symbol(code):
    """任意受支持写法 → (同花顺代码, 市场号, 带前缀的代码)。市场号按 2026-12-14 逐类实测。"""
    digits, market = norm_ticker(code), get_prefix(code)
    if market == "bj":
        return digits, "151", "bj" + digits
    if market == "sh":
        if digits.startswith("000"):                       # 沪市指数：000001 → 1A0001，其余 → 1B0xxx
            return ("1A" if digits in ("000001", "000002", "000003") else "1B") + digits[2:], "16", "sh" + digits
        if digits.startswith("5"):
            return digits, "20", "sh" + digits             # ETF / LOF / REITs
        return digits, "18" if digits.startswith("900") else "17", "sh" + digits
    if digits.startswith("399"):
        return digits, "32", "sz" + digits
    if digits.startswith(("15", "16", "18")):
        return digits, "36", "sz" + digits
    if digits.startswith("12"):
        return digits, "35", "sz" + digits                 # 深市可转债
    if digits.startswith("11"):
        return digits, "19", "sh" + digits                 # 沪市可转债；get_prefix 把 11 开头当深市，这里改回来
    return digits, "34" if digits.startswith("200") else "33", "sz" + digits


@_v39_contract
def ths_kline(code, period="day", adjust="", start=None, end=None):
    """同花顺 K 线：沪深北个股、ETF / LOF、可转债、沪深指数；日 / 周 / 月全历史 + 1~60 分钟。带成交额。

    period: day / week / month（全历史）；m1（近两个月）/ m5 / m15 / m30 / m60（约近 10 个月）。
            分钟线要更早的：来源几台服务器存的深度不同，有时给得到（实测到过 2024-01）、有时只给近 10 个月还不报错；
            第一根晚于 start 时，本函数会再取一次日线核对：那几天其实有成交就抛 ValueError 并写明这次最早到哪天，可以重试几次；
            没有成交（放假、还没上市、停牌）就照常返回
    adjust: ''（不复权，默认）/ 'qfq' / 'hfq'；分钟线和指数只能用 ''
    start / end: 'YYYY-MM-DD'，不给 start 取来源有的全部
    volume 一律是股（基金是份、可转债是张的来源原始计数），amount 是元——不用区分科创板。
    前复权和腾讯一样是等差口径，高分红老股早年会被减成负数：区间里出现 ≤0 的价格直接抛 RuntimeError，
    长区间请取不复权、再用 §1.6 的因子按比例复权。
    """
    period = str(period).lower()
    if period not in _THS_PERIODS:
        raise ValueError("period 只能是 " + " / ".join(_THS_PERIODS))
    if adjust not in _THS_ADJUST:
        raise ValueError("adjust 只能是 '' / 'qfq' / 'hfq'")
    ths_code, market, symbol = _ths_symbol(code)
    is_minute = period.startswith("m") and period != "month"
    if adjust and (is_minute or market in ("16", "32")):
        raise ValueError("分钟线和指数没有复权价，adjust 请留空")
    first = datetime.strptime(_v39_date(start), "%Y-%m-%d").replace(tzinfo=_BEIJING) if start else None
    last = (datetime.strptime(_v39_date(end), "%Y-%m-%d").replace(tzinfo=_BEIJING) if end
            else datetime.now(_BEIJING).replace(hour=0, minute=0, second=0, microsecond=0)) + timedelta(days=1)
    if first and first >= last:
        raise ValueError("start 不能晚于 end")
    body = {"code_list": [{"codes": [ths_code], "market": market}],
            "data_fields": ["1", "7", "8", "9", "11", "13", "19"], "trade_class": "intraday",
            "time_period": _THS_PERIODS[period], "trade_date": -1,
            "begin_time": int(first.timestamp() * 1000) if first else 0,
            "end_time": int(last.timestamp() * 1000) - 1, "adjust_type": _THS_ADJUST[adjust]}
    response = _v39_http(THS_KLINE_URL, data=json.dumps(body), method="POST", timeout=(8, 40),
                         headers={"Content-Type": "application/json", "Referer": "https://stock.10jqka.com.cn/"})
    payload = _v39_json(response)
    if not isinstance(payload, dict) or payload.get("status_code") != 0 or not isinstance(payload.get("data"), dict):
        raise RuntimeError(f"同花顺 K 线返回错误: {str(payload)[:160]}")
    series = _v39_rows(payload["data"].get("quote_data"), "同花顺 K 线 quote_data")
    bars = series[0].get("value") if series else None
    if bars and (str(series[0].get("code")), str(series[0].get("market"))) != (ths_code, market):
        raise RuntimeError(f"同花顺返回的是 {series[0].get('market')}:{series[0].get('code')}，不是请求的 {market}:{ths_code}")
    if bars and series[0].get("data_fields") != body["data_fields"]:
        raise RuntimeError(f"同花顺 K 线的列变了: {series[0].get('data_fields')}")
    if not bars:
        raise ValueError(f"同花顺没有 {symbol} 在所给区间的 {period} K 线（代码不存在 / 未上市 / 停牌区间 / 超出可取深度）")
    rows, previous = [], None
    for bar in bars:
        if not isinstance(bar, list) or len(bar) != 7:
            raise RuntimeError(f"同花顺 K 线行格式改变: {str(bar)[:120]}")
        stamp = datetime.fromtimestamp(_v39_req_num(bar[0], "time") / 1000, _BEIJING)
        if previous is not None and stamp <= previous:
            raise RuntimeError(f"同花顺 K 线 {symbol} 时间没有递增（{stamp}），结果不可信")
        previous = stamp
        if not (first is None or stamp >= first) or stamp >= last:
            continue                                        # 周 / 月线会带上区间边缘的一根
        rows.append({"datetime" if is_minute else "date":
                     stamp.strftime("%Y-%m-%d %H:%M" if is_minute else "%Y-%m-%d"),
                     **{name: _v39_req_num(value, name) for name, value in
                        zip(("open", "high", "low", "close", "volume"), bar[1:6])},
                     "amount": _v39_num(bar[6])})             # 复权线最早的几根来源没给成交额
    if not rows:
        raise ValueError(f"同花顺没有 {symbol} 在所给区间的 {period} K 线")
    if is_minute and first and rows[0]["datetime"][:10] > first.strftime("%Y-%m-%d"):
        begin = datetime.strptime(rows[0]["datetime"][:10], "%Y-%m-%d")
        try:                                                # 少的那几天到底有没有成交，拿日线核对
            daily = ths_kline(code, start=first.strftime("%Y-%m-%d"), end=(begin - timedelta(days=1)).strftime("%Y-%m-%d"))
            missed = list(daily.loc[daily["volume"] > 0, "date"])
        except ValueError:
            missed = []
        if missed:
            raise ValueError(f"同花顺 {symbol} 的 {period} 线这次最早只给到 {begin:%Y-%m-%d}，但 {missed[0]} 起就有成交（超出来源深度）；"
                             "来源各服务器深度不同，可以重试几次，或把 start 改到这天之后")
    if any(min(r["open"], r["high"], r["low"], r["close"]) <= 0 for r in rows):
        raise RuntimeError("同花顺价格出现 ≤0（等差复权口径的副作用）；请改用 adjust='' 再按 §1.6 比例因子复权")
    frame = _v39_frame(rows, "ths", THS_KLINE_URL)
    frame.insert(0, "code", symbol)
    frame.insert(1, "adjust", adjust or "none")
    return frame
```
<!-- v311-ths-kline:end -->

```python
bj = ths_kline("920982", start="2026-01-01")                  # 北交所日线（腾讯取不到）
idx = ths_kline("sh000300", period="week")                     # 沪深 300 周线，带成交额
m5 = ths_kline("510300", period="m5", start="2026-12-01")     # ETF 5 分钟线
```

---
