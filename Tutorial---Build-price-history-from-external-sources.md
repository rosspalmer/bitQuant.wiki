##_In Progress_

# Tutorial - Build price history from external sources

bitQuant supports several data sources which can be used to build a complete price history.
- `bchart_csv` loads a CSV file downloaded from BitcoinCharts
- `request(typ=quandl)` will ping [Quandl](https://www.quandl.com/) API for EOD price history.
- `since_history` will ping exchange APIs for trade history and work backwards using **since** parameter.

##BitcoinCharts CSV Import

Download a complete **trade** history CSV from [BitcoinCharts](http://api.bitcoincharts.com/v1/csv/).

_Note: The csv file comes hidden, used CTRL + H to find_

Run `bchart_csv` with exchange, symbol, frequency, and file path parameters.

The **trade** history will be converted to a OLHCV **price** history and returned as a DataFrame.

Also, the optional parameter `to_sql=yes` can be used to insert the price history into SQL.

    >> prc = bq.bchart_csv('bitfinex','btcusd','d','/home/ross/edu/.bitfinexUSD.csv',to_sql='yes')
    >> print prc

                      open        low        high       close         volume  \
    date                                                                       
    2013-04-01   93.170000   92.49999  105.900000  102.370000    4919.654127   
    2013-04-02  102.800000   99.00000  118.388067  117.989990    9084.832816   
    2013-04-03  116.579097  101.51088  146.880000  134.952969   12909.402178   
    2013-04-04  131.779686  119.00000  143.000000  132.681000    6910.100414   
    2013-04-05  132.750000  131.50300  145.000000  140.000000    4838.184972   
    2013-04-06  141.000000  140.90200  144.000000  143.970000    2170.750303   
    2013-04-07  144.000000  143.50100  174.400000  174.400000    3735.130317   

                      vwap freq  exchange  symbol   timestamp  source  
    date                                                               
    2013-04-01  100.027564    d  bitfinex  btcusd  1364774400  bchart  
    2013-04-02  108.687953    d  bitfinex  btcusd  1364860800  bchart  
    2013-04-03  127.975861    d  bitfinex  btcusd  1364947200  bchart  
    2013-04-04  131.610029    d  bitfinex  btcusd  1365033600  bchart  
    2013-04-05  138.356299    d  bitfinex  btcusd  1365120000  bchart  
    2013-04-06  142.997005    d  bitfinex  btcusd  1365206400  bchart  

##Quandl EOD price history

For the supported exchanges below, the `request` class can get used to ping [Quandl](https://www.quandl.com/) API for complete EOD price history.
- `bitfinex`
- `bitstamp`
- `btce`

Create the `request` class and use `get` to return price history DataFrame.

    >> r = b.request('bitfinex','btcusd',typ='quandl')
    >> prc = r.get()
    >> print prc

    
    
 