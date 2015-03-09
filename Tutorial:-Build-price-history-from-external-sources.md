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

    >> r = bq.request('bitfinex','btcusd',typ='quandl')
    >> prc = r.get()
    >> print prc

                                   open        high        low       close  \
    date                                                                 
    2015-03-08 07:00:00  276.980000  278.680000  271.61000  274.560000   
    2015-03-07 07:00:00  273.270000  280.760000  270.55000  276.970000   
    2015-03-06 07:00:00  277.690000  279.750000  268.80000  273.360000   
    2015-03-05 07:00:00  272.920000  284.990000  262.00000  277.690000   
    2015-03-04 07:00:00  283.800000  285.990000  267.00000  273.330000   
    
                                volume        vwap   timestamp freq  source  \
    date                                                                      
    2015-03-08 07:00:00   13697.403039  275.552954  1425798000    d  quandl   
    2015-03-07 07:00:00   22856.945604  275.955437  1425711600    d  quandl   
    2015-03-06 07:00:00   40276.571970  273.695268  1425625200    d  quandl   
    2015-03-05 07:00:00   66108.884634  271.889009  1425538800    d  quandl   
    2015-03-04 07:00:00   71521.587766  277.886483  1425452400    d  quandl   
 
The price history can be inserted into SQL using the `to_sql` function.

`get` is run by the `to_sql` function so you do not need to do both.

    >> prc = r.to_sql()
    >> print prc

                                   open        high        low       close  \
    date                                                                 
    2015-03-08 07:00:00  276.980000  278.680000  271.61000  274.560000   
    2015-03-07 07:00:00  273.270000  280.760000  270.55000  276.970000   
    2015-03-06 07:00:00  277.690000  279.750000  268.80000  273.360000   
    2015-03-05 07:00:00  272.920000  284.990000  262.00000  277.690000   
    2015-03-04 07:00:00  283.800000  285.990000  267.00000  273.330000   
    
                                volume        vwap   timestamp freq  source  \
    date                                                                      
    2015-03-08 07:00:00   13697.403039  275.552954  1425798000    d  quandl   
    2015-03-07 07:00:00   22856.945604  275.955437  1425711600    d  quandl   
    2015-03-06 07:00:00   40276.571970  273.695268  1425625200    d  quandl   
    2015-03-05 07:00:00   66108.884634  271.889009  1425538800    d  quandl   
    2015-03-04 07:00:00   71521.587766  277.886483  1425452400    d  quandl

##Exchange API history

Some exchanges allow use of the `since=` API parameter which returns a trade history starting from a certain **trade id**. 

This means that a trade history can be built by pinging the API many times.

Below are the supported exchanges. **This function can a VERY long time to run**
- `coinbase`
- `btcchina`
- `okcoin`

Create the `since_history` object and use a `start` parameter within a day or two of your current date.

_Note: date format is 'm/d/yy'_

    >> sh = bq.since_history('coinbase','btcusd',start='3/7/15')
   
Every ten API pings, a status update will be returned showing the date of latest received trade history as well as the date the program is working back to.

    Last Date: 2015-03-08 17:45:40
    Goal Date: 2015-03-07 00:00:00

    **Later**

     Last Date: 2015-03-07 10:51:49
     Goal Date: 2015-03-07 00:00:00

After completing, print compiled trade history from `since_history` object.

     >> trd = sh.trd
     >> print trd

                                price  type      amount   timestamp  exchange  \
    date                                                                        
    2015-03-09 04:13:16  277.73000000  sell  0.01700000  1425874396  coinbase   
    2015-03-09 04:13:16  277.71000000  sell  0.28300000  1425874396  coinbase   
    2015-03-09 04:13:16  277.71000000  sell  0.30000000  1425874396  coinbase   
    2015-03-09 04:12:55  277.62000000   buy  4.72700000  1425874375  coinbase   
    2015-03-09 04:12:55  277.63000000   buy  0.30000000  1425874375  coinbase   
    2015-03-09 04:11:58  277.61000000   buy  1.74366279  1425874318  coinbase   
    ...                           ...   ...         ...         ...       ...  
    2015-03-07 06:51:10  271.99000000  sell  0.01240000  1425711070  coinbase   
    2015-03-07 06:50:55  271.99000000  sell  0.00660000  1425711055  coinbase   
    2015-03-07 06:50:55  271.99000000  sell  0.03340000  1425711055  coinbase   
    2015-03-07 06:50:39  271.99000000  sell  0.01000000  1425711039  coinbase   
    2015-03-07 06:50:24  271.95000000   buy  0.03000000  1425711024  coinbase   
    2015-03-07 06:49:54  271.99000000  sell  0.23000000  1425710994  coinbase

The `prc` function can be used to convert the trade history to a price history for a given frequency.

Setting the `to_sql` parameter to 'yes' will also insert the price history into SQL.

    >> prc = sh.prc('min',to_sql='yes')
    >> print prc  

                           open     low    high   close     volume        vwap  \
    date                                                                         
    2015-03-07 06:50:00  271.95  271.95  271.99  271.99   0.080000  271.975000   
    2015-03-07 06:51:00  272.09  271.75  272.09  272.08   5.870000  271.898211   
    2015-03-07 06:52:00  271.64  271.64  271.77  271.72   3.032416  271.713519   
    2015-03-07 06:53:00  271.70  271.70  271.70  271.70   0.250000  271.700000   
    2015-03-07 06:54:00  271.61  271.59  271.88  271.86   2.301062  271.706077   
    2015-03-07 06:55:00  271.90  271.61  271.90  271.68   4.135400  271.756382   
    ...                     ...     ...     ...     ...        ...         ... 
    2015-03-09 04:08:00  277.62  277.61  277.82  277.82  12.629763  277.644003   
    2015-03-09 04:09:00  277.71  277.71  277.75  277.74   0.858300  277.742856   
    2015-03-09 04:10:00  277.78  277.78  277.97  277.97   5.015700  277.810079   
    2015-03-09 04:11:00  277.97  277.61  278.00  277.86  40.101300  277.924451   
    2015-03-09 04:12:00  277.63  277.62  277.63  277.62   5.027000  277.620597   
