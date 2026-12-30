# CONTEXT — ネットネット株スクリーナー

このファイルは `make_context.py` が自動生成します。手で編集しないでください。
相談時はこれ一枚を渡し、必要なスクリプト本体は指名して別途渡します。

- 生成: 2026-12-31 04:28 JST
- コミット: `daf9ae1` (main) / 2026-12-29 17:24

## いまの状態

- 発行済株式数の充足: 3,858/3,862 (99.9%)
- ネットネット候補（東証）: 163件
- ネットネット候補（地方）: 5件
- 名証: 掲載328件 / 期間内に約定105件 （相場日 2026-12-30 / 蓄積 20営業日）
- 東証重複の判別: run_screener_local.py 側で実施（結果は net_net_candidates_local.csv の is_local_only 列）
- 名証の蓄積: 40営業日分 (2026-11-02 〜 2026-12-30)

## スクリプト

| ファイル | 行数 | sha1 | 更新 | 概要 |
| --- | ---: | --- | --- | --- |
| update_financials.py | 938 | `24191771` | 2026-12-31 04:06 |  |
| financials.py | 155 | `7d573865` | 2026-12-31 04:06 | financial_cache.csv の読み込み・正規化・妥当性チェック。 |
| run_screener.py | 492 | `1de82932` | 2026-12-31 04:06 |  |
| run_screener_local.py | 300 | `424a664f` | 2026-12-31 04:06 | 地方単独上場（現状は名証）のネットネット候補を抽出し、 |
| price_metrics.py | 246 | `8db84eec` | 2026-12-31 04:06 | ネットネットスクリーナー用の価格指標を計算して列として追加するモジュール。 |
| save_history.py | 197 | `386a7ea7` | 2026-12-31 04:06 |  |
| jpx_alerts.py | 138 | `c1e4138c` | 2026-12-31 04:06 | JPX が公開している監理・整理銘柄一覧を取得し、DataFrame で返す。 |
| fetch_jpx_listed.py | 244 | `227df474` | 2026-12-31 04:06 | JPXが公開している「東証上場銘柄一覧」を取得し、証券コードの一覧を作る。 |
| fetch_local_prices.py | 478 | `37172d10` | 2026-12-31 04:06 | 名証（名古屋証券取引所）の株式相場表PDFから株価・売買高を抽出する。 |
| generate_html.py | 133 | `4b7dee36` | 2026-12-31 04:06 | 社名を取り出す。 |
| generate_local_html.py | 249 | `61df2e74` | 2026-12-31 04:06 | 地方市場（名証）版ネットネット候補ページの生成。 |
| generate_shortlist.py | 522 | `585b5419` | 2026-12-31 04:06 | net_net_candidates.csv（run_screener.py が出力、price_metrics.py で価格指標付与済み） |
| make_context.py | 300 | `22a7bda8` | 2026-12-31 04:06 | リポジトリの現状を CONTEXT.md 一枚にまとめる。 |

## データファイル

### financial_cache.csv

- 行数: 3,862 / 列数: 29 / 更新: 2026-12-31 04:06
- 列: `sec_code`, `filer_name`, `current_assets`, `total_liabilities`, `total_assets`, `equity_value`, `equity_type`, `equity_ratio`, `equity_basis`, `equity_total`, `equity_total_type`, `equity_ratio_total`, `equity_parent`, `equity_parent_type`, `equity_ratio_parent`, `cash_and_equivalents`, `cash_basis`, `cash_bs`, `cash_cf`, `shares_outstanding`, `shares_as_of`, `shares_source`, `doc_id`, `submit_date`, `doc_type`, `accounting_standard`, `consolidated`, `fiscal_period`, `bs_date`

```
sec_code  filer_name current_assets total_liabilities total_assets equity_value equity_type equity_ratio equity_basis equity_total equity_total_type equity_ratio_total  equity_parent equity_parent_type equity_ratio_parent cash_and_equivalents cash_basis       cash_bs       cash_cf shares_outstanding shares_as_of                    shares_source   doc_id submit_date doc_type accounting_standard consolidated fiscal_period    bs_date
    3955     株式会社イムラ     8767000000        9543000000  27781000000  18238000000   NetAssets        65.65        total  18238000000         NetAssets              65.65  16320000000.0 ShareholdersEquity               58.75         2112000000.0         bs  2112000000.0  1980000000.0         10729370.0   2026-09-14 NumberOfIssuedSharesAsOfFilingDa S100Z1WA  2026-09-15      160              J-GAAP           連結    2027-01-31 2026-07-31
    3191 株式会社ジョイフル本田    57948000000       41234000000 167672000000 126438000000   NetAssets        75.41        total 126438000000         NetAssets              75.41 124831000000.0 ShareholdersEquity               74.45        25193000000.0         bs 25193000000.0 24974000000.0         63784612.0   2026-09-15 NumberOfIssuedSharesAsOfFilingDa S100Z1T7  2026-09-15      120              J-GAAP           連結    2026-06-20 2026-06-20
```

### stock_cache.csv

- 行数: 3,075 / 列数: 8 / 更新: 2026-12-31 04:28
- 列: `sec_code`, `ticker`, `price`, `shares`, `market_cap`, `status`, `updated_at`, `shares_updated_at`

```
sec_code ticker  price    shares    market_cap  status updated_at shares_updated_at
    6546 6546.T 1082.0 5285649.0  5719072218.0 SUCCESS 2026-12-30        2026-12-11
    7115 7115.T 1322.0 9826788.0 12991013736.0 SUCCESS 2026-12-30        2026-12-11
```

### net_net_candidates.csv

- 行数: 163 / 列数: 29 / 更新: 2026-12-31 04:28
- 列: `sec_code`, `company_name`, `ticker`, `price`, `market_cap`, `ncav`, `nc_ratio`, `equity_ratio`, `cash_and_equivalents`, `net_cash`, `net_cash_ratio`, `current_assets`, `total_liabilities`, `total_assets`, `accounting_standard`, `consolidated`, `fiscal_period`, `bs_date`, `submit_date`, `調整後終値`, `前日比%`, `5日騰落%`, `20日騰落%`, `60日安値乖離%`, `120日安値乖離%`, `52週安値乖離%`, `52週高値乖離%`, `停滞日数`, `20日平均売買代金(百万円)`

```
sec_code    company_name ticker price   market_cap        ncav           nc_ratio equity_ratio cash_and_equivalents     net_cash       net_cash_ratio current_assets total_liabilities total_assets accounting_standard consolidated fiscal_period    bs_date submit_date 調整後終値 前日比% 5日騰落% 20日騰落% 60日安値乖離% 120日安値乖離% 52週安値乖離% 52週高値乖離% 停滞日数 20日平均売買代金(百万円)
    8165         株式会社千趣会 8165.T  62.0 2900095694.0 10282000000 3.5454002505063547        71.03         6478000000.0 -531000000.0 -0.18309740644027175    17291000000        7009000000  24190000000              J-GAAP           連結    2026-12-31 2026-06-30  2026-08-18  62.0  1.6   1.6   -1.6     17.0      17.0     17.0    -70.2    2           44.5
    7034 株式会社プロレド・パートナーズ 7034.T 291.0 3181093854.0 10348348000 3.2530784927919325        85.15         5667289000.0 3609190000.0   1.1345751385051717    12406447000        2058099000  13861295000              J-GAAP           連結    2026-10-31 2026-04-30  2026-06-15 291.0 -5.5  27.6   18.8     29.3      29.3     29.3    -52.4    1           45.9
```

### net_net_candidates_local.csv

- 行数: 5 / 列数: 38 / 更新: 2026-12-31 04:28
- 列: `sec_code`, `company_name`, `local_name`, `market`, `sector`, `price`, `price_date`, `days_since_trade`, `traded_days_20`, `avg_turnover_20`, `avg_turnover_20_m`, `window_days`, `as_of`, `shares`, `shares_as_of`, `shares_age_days`, `shares_stale`, `shares_source`, `market_cap`, `ncav`, `nc_ratio`, `equity_ratio`, `cash_and_equivalents`, `net_cash`, `net_cash_ratio`, `current_assets`, `total_liabilities`, `total_assets`, `accounting_standard`, `consolidated`, `fiscal_period`, `bs_date`, `submit_date`, `alert_section`, `is_supervised`, `is_tse_listed`, `is_local_only`, `tse_list_as_of`
- ⚠ 全行が空の列: `alert_section`

```
sec_code   company_name local_name market sector  price price_date days_since_trade traded_days_20 avg_turnover_20 avg_turnover_20_m window_days      as_of    shares shares_as_of shares_age_days shares_stale                    shares_source   market_cap        ncav           nc_ratio equity_ratio cash_and_equivalents     net_cash      net_cash_ratio current_assets total_liabilities total_assets accounting_standard consolidated fiscal_period    bs_date submit_date alert_section is_supervised is_tse_listed is_local_only tse_list_as_of
    8071 東海エレクトロニクス株式会社       東海エレ  メイン市場    卸売業 3060.0 2026-12-30              0.0             11         1573620               1.6          20 2026-12-30 2360263.0   2026-11-12              48        False NumberOfIssuedSharesAsOfFilingDa 7222404780.0 12531885000 1.7351402173833852        62.96        11813183000.0  541176000.0 0.07493016751132578    23803892000       11272007000  30428041000              J-GAAP           連結    2027-03-31 2026-09-30  2026-11-12                       False         False          True       20261212
    6142       富士精工株式会社       富士精工  メイン市場    機 械 1950.0 2026-12-30              0.0             19         4056330               4.1          20 2026-12-30 3606778.0   2026-10-13              78        False NumberOfIssuedSharesAsOfFilingDa 7033217100.0 10425458000 1.4823171035058764        78.79         8507785000.0 2615847000.0  0.3719275209064711    16317396000        5891938000  27775311000              J-GAAP           連結    2027-02-28 2026-08-31  2026-10-13                       False         False          True       20261212
```

### screening_history.csv

- 行数: 16,306 / 列数: 14 / 更新: 2026-12-31 04:28
- 列: `date`, `sec_code`, `company_name`, `price`, `market_cap`, `ncav`, `ncav_ratio`, `cash_and_equivalents`, `net_cash`, `net_cash_ratio`, `operating_income`, `operating_cf`, `equity_ratio`, `rank`
- ⚠ 全行が空の列: `operating_income`, `operating_cf`

```
      date sec_code    company_name price   market_cap        ncav        ncav_ratio cash_and_equivalents      net_cash     net_cash_ratio operating_income operating_cf equity_ratio rank
2026-08-18     5103  昭和ホールディングス株式会社   4.0  303389384.0   884713000 2.916097420205052         1764250000.0 -1292714000.0 -4.260907164767506                                      41.99    1
2026-08-18     7034 株式会社プロレド・パートナーズ 375.0 4099347750.0 10348348000  2.52438891040654         5667289000.0  3609190000.0 0.8804303074800132                                      85.15    2
```

### invalid_financials.csv

- 行数: 3 / 列数: 12 / 更新: 2026-12-31 04:07
- 列: `sec_code`, `filer_name`, `company_name`, `current_assets`, `total_liabilities`, `total_assets`, `equity_value`, `equity_ratio`, `doc_id`, `fiscal_period`, `bs_date`, `submit_date`

```
sec_code       filer_name     company_name current_assets total_liabilities total_assets equity_value equity_ratio   doc_id fiscal_period    bs_date submit_date
    9444 株式会社トーシンホールディングス 株式会社トーシンホールディングス     3849678000       19569805000  19198561000   -371244000        -1.93 S100ZPZH    2026-11-20 2026-11-08  2026-12-23
    7709        クボテック株式会社        クボテック株式会社      523498000         825776000    805298000    -20478000        -2.54 S100YT1F    2027-03-31 2026-09-30  2026-11-12
```

### invalid_financials_local.csv

- 行数: 3 / 列数: 12 / 更新: 2026-12-31 04:28
- 列: `sec_code`, `filer_name`, `company_name`, `current_assets`, `total_liabilities`, `total_assets`, `equity_value`, `equity_ratio`, `doc_id`, `fiscal_period`, `bs_date`, `submit_date`

```
sec_code       filer_name     company_name current_assets total_liabilities total_assets equity_value equity_ratio   doc_id fiscal_period    bs_date submit_date
    9444 株式会社トーシンホールディングス 株式会社トーシンホールディングス     3849678000       19569805000  19198561000   -371244000        -1.93 S100ZPZH    2026-11-20 2026-11-08  2026-12-23
    7709        クボテック株式会社        クボテック株式会社      523498000         825776000    805298000    -20478000        -2.54 S100YT1F    2027-03-31 2026-09-30  2026-11-12
```

### processed_docs.csv

- 行数: 6,836 / 列数: 1 / 更新: 2026-12-31 04:07
- 列: `doc_id`

```
  doc_id
S100YI9D
S100YI97
```

### jpx_alerts_cache.csv

- 行数: 8 / 列数: 4 / 更新: 2026-12-31 04:28
- 列: `コード`, `銘柄名`, `指定年月日`, `区分`

```
 コード             銘柄名      指定年月日 区分
3664         （株）ＷＩＺＥ 2027/01/01 監理
4053 （株）Ｓｕｎ　Ａｓｔｅｒｉｓｋ 2027/01/01 監理
```

### tse_listed.csv

- 行数: 4,443 / 列数: 4 / 更新: 2026-12-31 04:06
- 列: `sec_code`, `company_name`, `market`, `as_of`

```
sec_code           company_name     market    as_of
    1301                     極洋 プライム（内国株式） 20261212
    1305 ｉＦｒｅｅＥＴＦ　ＴＯＰＩＸ（年１回決算型）    ETF・ETN 20261212
```

### local_price_history.csv

- 行数: 12,483 / 列数: 12 / 更新: 2026-12-31 04:28
- 列: `date`, `sec_code`, `name`, `market`, `sector`, `alert_section`, `is_supervised`, `close`, `last_quote`, `volume_k`, `traded`, `turnover`

```
      date sec_code     name market sector alert_section is_supervised close last_quote volume_k traded turnover
2026-11-02     138A 光フードサービス ネクスト市場    小売業                       False           3110.0      0.0  False      0.0
2026-11-02     1438     岐阜造園  メイン市場    建設業                       False           1967.0      0.0  False      0.0
```

### local_prices.csv

- 行数: 328 / 列数: 15 / 更新: 2026-12-31 04:28
- 列: `sec_code`, `name`, `market`, `sector`, `alert_section`, `is_supervised`, `price`, `price_date`, `last_quote`, `traded_days_20`, `avg_turnover_20`, `avg_turnover_20_m`, `days_since_trade`, `window_days`, `as_of`

```
sec_code     name market sector alert_section is_supervised  price price_date last_quote traded_days_20 avg_turnover_20 avg_turnover_20_m days_since_trade window_days      as_of
    6623      愛知電 プレミア市場   電気機器                       False 8450.0 2026-12-30                        20       106513900             106.5              0.0          20 2026-12-30
    680A パイフォトニクス ネクスト市場   電気機器                       False 2700.0 2026-12-30                        10        83413710              83.4              0.0          20 2026-12-30
```

## 出力ページ

- index.html: 66 KB / 更新 2026-12-31 04:28
- shortlist.html: 130 KB / 更新 2026-12-31 04:28
- local.html: 8 KB / 更新 2026-12-31 04:28
