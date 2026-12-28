---
title: Updating Stock Data in Google Sheets Online with the Futu API
date: 2023-04-14 19:00:00 +0800
tags: [stock]
slug: futu-update-stock-data-with-futuapi-and-google-sheets
---

For viewing and analyzing basic stock data, online spreadsheets are actually a very good analysis tool. Filtering, sorting, pivot charts, and similar operations are extremely convenient.

Google Docs provides a very powerful function, [`GOOGLEFINANCE`](https://support.google.com/docs/answer/3093281?hl=zh-Hans), which can fetch fairly rich stock data. `GOOGLEFINANCE("SHE:001309","price")` can get the latest price, but it does not support Shanghai-listed stocks, only Shenzhen-listed ones, so I had to give it up. Tencent Docs provides a more basic `STOCK` function that can fetch fairly basic stock data. So how can we handle more complex stock data processing? Google Docs provides an API for related data operations, and the Futu API also provides complete stock data retrieval. Combining the two, we can implement the full workflow.

```mermaid
graph LR

A[Fetch the stock list from the sheet via the Google API]
B[Fetch quote data for those stocks via the Futu API]
C[Update quote data in the sheet via the Google API]

A-->B-->C
```

Let's look at the result directly:

- This is the current Google Sheets content, with only stock codes and no other information

  ![image-20230414200118396](https://pic-1251468582.file.myqcloud.com/pic/2023/04/14/777ecb.png)

- This is the result after running the script, with all content filled in automatically (the columns here can be adjusted dynamically)

  ![image-20230414200156119](https://pic-1251468582.file.myqcloud.com/pic/2023/04/14/d4e1ef.png)

Here is a brief description of the technical details:

## Reading and updating sheet content via the Google API

Google provides very detailed [examples](https://developers.google.com/sheets/api/guides/values?hl=zh-cn#read_multiple_ranges), and you should be able to follow them directly. One thing to note: it seems to support only OAuth for operations, which is a bit inconvenient. I only added a thin wrapper. The interfaces exposed externally are as follows:

```python
try:
    sheets = GoogleSheets(token_file)
except InvalidCredentialException as err:
    DoAuth(token_file)
    sheets = GoogleSheets(token_file)

# Read a single range
print(sheets.GetValue(spreadsheet_id, 'A2:C3'))

# Read multiple ranges at once
print(sheets.BatchGetValue(spreadsheet_id, ['A2:B4', 'C2:D4']))

# Update multiple ranges
range_list = ['B3:C4', 'E3:F4']
values_list = [[['x1', 'x2'], ['x3', 'x4']], [['x5', 'x6'], ['x7', 'x8']]]
sheets.BatchUpdateValue(spreadsheet_id, range_list, values_list)

# Update a single range
sheets.UpdateValue(spreadsheet_id, 'A15:B16', [['xx', 'yy'], ['zz', 'hh']])
```

## Reading basic stock quotes via the Futu API

I also made a thin wrapper here. For details, see Futu's official documentation. We need to install FutuOpenD on a machine first. It can be installed on a server and listen on `0.0.0.0`, so various clients can call it directly.

```python
class FutuHelper:

    def __init__(self, host, port):
        self.quote_ctx = OpenQuoteContext(host, port)

    def __del__(self):
        self.quote_ctx.close()

    def GetMarketState(self, code_list):
        """Get the market state of the specified symbols
        Fetch stock_name (stock name) and market_state (trading status)
        Reference: https://openapi.futunn.com/futu-api-doc/quote/get-market-state.html
        """
        return self.quote_ctx.get_market_state(code_list)

    def GetMarketSnapshot(self, code_list):
        """Get a snapshot
        Fetch various price fields, including last price, open, high, low, latest, average, historical high, historical low, and so on, plus
        financial fields, including P/E ratio, total market cap, circulating market cap, net assets, net profit, earnings per share, share count, and so on
        Reference: https://openapi.futunn.com/futu-api-doc/quote/get-market-snapshot.html
        """
        return self.quote_ctx.get_market_snapshot(code_list)
```

## Processing stock quote data

To make it convenient to use Chinese column names in the sheet, I added a simple conversion layer and some custom fields. For example, Futu itself does not provide the change percentage, so we can calculate it from the latest price and yesterday's close. There are also some fields that make viewing easier, such as high-point comparison and low-point comparison.

![image-20230414200923885](https://pic-1251468582.file.myqcloud.com/pic/2023/04/14/91fee0.png)

The processing flow is relatively simple. The main data can be fetched via [`get_market_snapshot`](https://openapi.futunn.com/futu-api-doc/quote/get-market-snapshot.html). For extensions, we can add some historical candlestick fields, such as the 3-day high, the 3-day moving average, and so on.

## Going further

Once this workflow is in place, we can do more:

- Sync watchlists: read the watchlist from Google Docs and sync it via the Futu API. That way Google Docs can be maintained as the source data. Unfortunately Tonghuashun has no API for watchlist sync.

- Batch-update price alerts: read a specific stock list from Google Docs and batch-add price alerts via the Futu API.
