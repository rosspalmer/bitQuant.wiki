# Functions

    >>  import bitquant as bq
    >>  d = bq.data()

### Embedded `trd` and `prc` DataFrames

Many Data class functions will automatically add trades and price data to internal DataFrames which can be called at any time.

    --Trades
    d.trd

    --Price
    d.prc

### `add_trades`

    d.add_trades(exchange, symbol, limit='', since='',
                  auto_since='no', ping_limit=1.0)

Add API trade data request job and set parameters for future use.

- `exchange` : Bitcoin exchange **(str)**
- `symbol` : currency symbol **(str)**
- `limit` : limit number of trades returned in API request **(int)**
- `since` : return trades with a trade ID or timestamp greater than value **(int or mm/dd/yy)**
- `auto_since` : minimize size of returned data by only returning data from latest `since` value **('yes' or 'no')**
- `ping_limit` : set rate limit for API requests **(float in requests/sec)**


   