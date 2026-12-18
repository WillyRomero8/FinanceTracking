# FinanceTracking

Power BI model for tracking stock activity from XTB account exports.

## Setup

1. Export the account history from XTB (Excel). It has 3 sheets: *Closed Positions*, *Cash Operations* and *Open Positions*.
2. Put the `.xlsx` file in [src/](src/). You can keep several exports with overlapping dates there; duplicate rows are removed.
3. Open [powerbi/FinanceTracking.pbip](powerbi/FinanceTracking.pbip) in Power BI Desktop and click **Refresh**.
   - If the project is in another folder, change the `SourceFolder` parameter (*Transform data → Edit parameters*).
   - Power BI Desktop must allow Power BI Project files: *File → Options → Preview features → Power BI Project (.pbip) save option* (on by default in recent versions).

## Python environment

Python 3.12 with a virtual environment in `.venv/` (not committed). To rebuild it:

```powershell
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Activate it in a terminal with `.venv\Scripts\Activate.ps1`. In VS Code, choose *Python: Select Interpreter → .venv*.

## Model

Star schema. All amounts are in EUR, the account currency.

```
                 Calendar (Date)
                /       |        \
   CloseDate   /        | OpDate  \  OpenDate (inactive)
              /         |          \
 ClosedPositions   CashOperations   OpenPositions
              \         |          /
               \        | Ticker  /
                    Instrument
```

| Table | Grain | Source |
|---|---|---|
| `OpenPositions` | one open lot (position ID), from the **latest** export only | *Open Positions* sheet |
| `ClosedPositions` | one closed lot (partial closes are separate rows) | *Closed Positions* sheet, all exports |
| `CashOperations` | one cash movement | *Cash Operations* sheet, all exports |
| `Instrument` | one ticker | built from the three tables above |
| `Calendar` | one day | generated |
| `_Measures` | holds the measures only | none |

`CashOperations[OperationGroup]` sorts XTB's operation types into: Dividends (including CFD *dividend equivalent*), Dividend tax (*withholding tax* plus CFD *adjustment fee*), Interest, Interest tax, Deposits, Withdrawals, Buys, Sells, Fees and Other.

`OpenPositions` is a snapshot, so its relationship to `Calendar` is inactive. Date slicers do not change portfolio value or unrealized P/L.

## Measures

| Folder | Measures |
|---|---|
| 1. Portfolio | Market Value, Cost Basis, Unrealized P/L, Unrealized P/L %, Portfolio Weight %, Holdings, Open Lots, CFD Margin Used, Avg Days Held (Open), Snapshot Date |
| 2. Realized | Realized P/L, Closed Trades, Winning/Losing Trades, Win Rate, Gross Wins/Losses, Avg Win/Loss, Profit Factor, Realized Return %, Avg Holding Days (Closed) |
| 3. Income | Dividends Gross, Dividend Tax, Dividends Net, Dividend Tax Rate, Interest Net, Net Income, Dividends Net YTD, Dividends Net LTM, Yield on Cost (LTM), Dividend Payments |
| 4. Cash flow | Deposits, Withdrawals, Net Deposits, Buys, Sells, Net Invested, Fees, Net Cash Movement, Cumulative Net Deposits |
| 5. Performance | Total P/L, Realized Gains + Income, Cumulative Realized P/L, Cumulative Net Income |

`Market Value` and `Unrealized P/L` match the totals XTB prints at the top of the *Open Positions* sheet. SELL (short CFD) lots count as negative value.

## Suggested report pages

**Overview**
- KPI cards: Market Value, Unrealized P/L, Unrealized P/L %, Realized P/L, Dividends Net YTD, Total P/L, Holdings.
- Donut chart: Portfolio Weight % by `Instrument[DisplayName]`.
- Line chart: Cumulative Net Deposits and Cumulative Realized P/L by `Calendar[YearMonth]`.

**Holdings**
- Table by `Instrument[DisplayName]` with Market Value, Cost Basis, Unrealized P/L, Unrealized P/L %, Portfolio Weight % and Avg Days Held (Open).
- Bar chart: Unrealized P/L by instrument, sorted.
- Slicers: `OpenPositions[Category]` (STOCK/CFD), `Instrument[Country]`.

**Dividends**
- Column chart: Dividends Net by `Calendar[YearMonth]`.
- Bar chart: Dividends Net by instrument.
- Cards: Dividends Net LTM, Yield on Cost (LTM), Dividend Tax Rate.

**Trades**
- Cards: Closed Trades, Win Rate, Profit Factor, Avg Win, Avg Loss.
- Table of `ClosedPositions` rows with Realized P/L, HoldingDays and Result.
- Column chart: Realized P/L by `Calendar[YearMonth]`.

## Limitations

- XTB's export only covers the period you choose (the current file covers 2025-12-31 to 2026-12-11). Realized P/L, dividends and cash flows before that period are missing. Open positions are complete because they are a snapshot. For full history, export from the account start date or add older exports to `src/`.
- No cash balance: the export has no opening balance, so only the net cash movement for the period is available.
- `Cost Basis` for CFDs is the notional value at open, not the margin you posted.
- `Instrument[Currency]` and `[Country]` are inferred from the ticker suffix (`.US`, `.NL`, ...).

## Buys vs S&P 500 (Trades page)

`BuyLots` has one row per BUY lot, open or closed, dated by purchase date, so a `Calendar[Year]` filter means "the buys I made that year". For each lot the model works out what the same euros would have earned in the benchmark if bought the same day and valued on the same end date. The end date is the export date for open lots and the sale date for closed lots.

- The benchmark is the `BenchmarkTicker` parameter, set to `SXR8.DE` (iShares Core S&P 500 UCITS ETF Acc, in EUR on Xetra). Its price includes reinvested dividends and the EUR/USD effect. Daily prices are downloaded from Yahoo Finance at every refresh.
- `Profit (Buys)` = price profit + net dividends paid on those positions, matched by position ID. This makes it comparable with an accumulating fund.
- `Return vs S&P 500` and `Profit vs S&P 500` are positive when your buys beat the S&P 500.
- Dividends only cover the exported period. Older buys miss the dividends they paid before it, so their return is understated. Export the full history to fix that.
- Yahoo Finance's price service is unofficial and may change. If the `Benchmark` table fails to refresh, the rest of the model still loads.

## Logos, sectors and asset classes

[src/instrument_info.csv](src/instrument_info.csv) has one row per ticker: `Ticker,Sector,AssetClass,LogoUrl,LogoBackground`. When you buy a new stock, add a row and refresh.

`LogoBackground` is the colour of the logo cell in tables. White logos (Visa, Amazon, UnitedHealth, Invesco QQQ) use dark `#1F2937`; all others use `#FFFFFF`. Leave it empty for white.

- If a ticker is missing from the CSV, its logo comes from `https://financialmodelingprep.com/image-stock/<SYMBOL>.png` and its sector is "Unclassified".
- If a logo is wrong or missing, put any public image URL in `LogoUrl`. Non-US listings often need the US ticker: `ADYEN.NL` uses `ADYEY`, and XTB's `GOOGC.US` uses `GOOG`.
- `Instrument[LogoUrl]` is tagged as an Image URL. Add it to a table, matrix or button slicer to show the logo. Use the `Selected Logo` measure in a card. In a table, set the image size under *Format → Image size*.
- Logos are loaded from that website when the report is viewed, so they need an internet connection.
