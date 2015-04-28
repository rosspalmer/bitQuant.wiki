# **Data** Functions

### Embedded `trd` and `prc` DataFrames

Many Data class functions will automatically add trades (**trd**) and price (**prc**) data to internal DataFrames which can be called at any time.

    .trd
    .prc

### `add_trades`

    .add_trades(exchange, symbol, limit='', since='',
                  auto_since='no', ping_limit=1.0)

Add API trade data request job and set parameters for future use.

- `exchange` : Bitcoin exchange **(str)**
- `symbol` : currency symbol **(str)**
- `limit` : limit number of trades returned in API request **(int)**
- `since` : return trades with a trade ID or timestamp greater than value **(int or mm/dd/yy)**
- `auto_since` : minimize size of returned data by only returning data from latest `since` value **('yes' or 'no')**
- `ping_limit` : set rate limit for API requests **(float in requests/sec)**

### `get_trades`

    .get_trades(exchange='', symbol='', start='')

Pull trades data from SQL database and add to internal `trd` DataFrame.

- `exchange` : Bitcoin exchange **(str)**
- `symbol` : currency symbol **(str)**
- `start` : beginning timestamp **(int or mm/dd/yy)**

### `run_trades`

    .run_trades(exchange, symbol)

Run API trade data request job and add data to internal `trd` DataFrame.

- `exchange` : Bitcoin exchange **(str)**
- `symbol` : currency symbol **(str)**

### `run_loop`

Run a loop of all API trade data request jobs, add data to internal `trd` DataFrame, and dump data to SQL.

    .run_loop(time, to_sql=60)

- `time` : number of seconds to run loop (**int**)
- `to_sql` : number of seconds between data dumps to SQL (**int**)

