#Tutorial - Basics

    >> import bitquant as bq

##Create `sqlite` database

Navigate to the folder you would like to keep the database in and run the SQL setup function.

    >> bq.sql.setup()

Input '1' and type in a name for your database

    -----SQL Database setup-----
    
    Select SQL type
    (1) sqlite
    (2) MySQL
    : 1
    
    Filepath: test

A text file used to access the SQL database and the `sqlite` database be created in your current location

    ross@ross:~/edu$ dir
    auth_sql  test

**Note: You must navigate to this location to access the database in the future**

##Insert or Select data into/from SQL database

Create a `request` object to ping exchange API for trade history and insert (or ignore) in SQL database

    >> ping = bq.request('bitfinex','btcusd',limit=7)
    >> ping.to_sql()

Select **all** trade history from SQL database and return as `pandas` DataFrame

    >> trd = bq.trades_df()
    >> print trd

             amount  exchange  price      tid   timestamp type  symbol
    0   0.05  bitfinex  239.8  5854300  1424750358  buy  btcusd
    1   0.06  bitfinex  239.8  5854299  1424750358  buy  btcusd
    2   0.11  bitfinex  239.8  5854298  1424750357  buy  btcusd
    3   0.09  bitfinex  239.8  5854297  1424750316  buy  btcusd
    4   0.08  bitfinex  239.8  5854296  1424750289  buy  btcusd
    5   1.89  bitfinex  239.8  5854295  1424750283  buy  btcusd
    6    0.1  bitfinex  239.8  5854294  1424750236  buy  btcusd

##Convert trade history into price history and store in SQL database

Build a larger library of trades

    >> ping = bq.request('bitfinex','btcusd',limit=5000)
    >> ping.to_sql()

Create `trades_to_price` object which pull trade data  from SQL and convert to `min` period a OLHCV price history DataFrame

    >> top = bq.trades_to_price('bitfinex','btcusd','min',0)
    >> print top.prc

                            open     low    high   close      volume freq  \
    date                                                                   
    2015-02-23 17:03:00  237.20  237.20  237.20  237.20    1.410000  min   
    2015-02-23 17:04:00  237.20  237.20  237.38  237.38   16.490000  min   
    2015-02-23 17:05:00  237.38  237.05  237.38  237.05    5.195306  min   
    2015-02-23 17:06:00  237.40  237.39  237.40  237.40    2.250000  min   
    2015-02-23 17:07:00  237.20  236.79  237.40  237.01  100.610000  min   
    2015-02-23 17:08:00  236.96  236.90  237.29  236.90    4.280094  min   
    2015-02-23 17:09:00  236.90  236.84  236.90  236.90    6.810000  min   
    2015-02-23 17:10:00  236.89  236.89  237.15  237.07    4.840000  min   
    2015-02-23 17:11:00  237.00  237.00  237.17  237.17    0.910000  min   
    2015-02-23 17:12:00  236.90  236.87  237.00  237.00    6.656618  min   

Insert price history into SQL database

    >> top.to_sql()

Return **all** price history from SQL database as DataFrame

    >> prc = bq.price_df()
    >> print prc
    
                          timestamp  exchange  symbol freq    open     low  \
    date                                                                     
    2015-02-23 17:03:00  1424710980  bitfinex  btcusd  min  237.20  237.20   
    2015-02-23 17:04:00  1424711040  bitfinex  btcusd  min  237.20  237.20   
    2015-02-23 17:05:00  1424711100  bitfinex  btcusd  min  237.38  237.05   
    2015-02-23 17:06:00  1424711160  bitfinex  btcusd  min  237.40  237.39   
    2015-02-23 17:07:00  1424711220  bitfinex  btcusd  min  237.20  236.79   
    2015-02-23 17:08:00  1424711280  bitfinex  btcusd  min  236.96  236.90   
    2015-02-23 17:09:00  1424711340  bitfinex  btcusd  min  236.90  236.84   
    2015-02-23 17:10:00  1424711400  bitfinex  btcusd  min  236.89  236.89   
    2015-02-23 17:11:00  1424711460  bitfinex  btcusd  min  237.00  237.00   
    2015-02-23 17:12:00  1424711520  bitfinex  btcusd  min  236.90  236.87   


   
