# Tutorial - Build price history from external sources

bitQuant supports several data sources which can be used to build a complete price history.
- `bchart_csv` loads a CSV file downloaded from BitcoinCharts
- `request(typ=quandl)` will ping [Quandl](https://www.quandl.com/) API for EOD price history.
- `since_history` will ping exchange APIs for trade history and work backwards using **since** parameter.

##BitcoinCharts CSV Import

Download a complete trade history CSV from [BitcoinCharts](http://api.bitcoincharts.com/v1/csv/).

_Note: The csv file comes hidden, used CTRL + H to find_

Run `bchart_csv` and input exchange, symbol, frequency, and file path to the CSV.

Also, the optional parameter `to_sql=yes` can be used to insert the price history into SQL.

    >> prc = bq.bchart_csv('bitfinex','btcusd','d','/home/ross/edu/.bitfinexUSD.csv',to_sql='yes')
    >> print prc




 