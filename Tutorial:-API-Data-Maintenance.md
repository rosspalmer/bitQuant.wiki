#Tutorial - API Data Maintenance

Automated data maintenance on SQL servers can be performed using the `cron` class.

The `cron` is meant to be used with a tool to regularly trigger a python script, such as [cronjob](http://www.thesitewizard.com/general/set-cron-job.shtml).

###Job types
- `tjob` - ping exchange API and insert data into SQL database
- `pjob` - Pull trade history data from SQL, convert to price history, and insert into SQL database

##Create `cron` script

`cron` class is designed to keep your data on SQL servers up to date.

    >> import bitquant as bq
    >> c = bq.cron()

Lets say you wanted to 

Use `add_tjob` to add **trade** job

    >> c.add_tjob('bitfinex','btcusd',limit=1000)
    >> c.add_tjob('bitstamp','btcusd',limit=500)
    >> c.add_tjob('coinbase','btcusd',limit=100)
    
##Run trade jobs

Setting the optional 'mode' variable will determine how the trade jobs are run.

With `log` set to 'yes', the script will output each **job** when it is run.

###Order Mode (Default setting)

The default **mode** setting will run trade jobs in sequential order. 

Run cron class for a given total run `time` of 5 minutes (300s). 

    >> c.run(300, log='yes')

    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 399, 'exchange': 'coinbase'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 1000, 'vel': 320, 'exchange': 'bitfinex'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 500, 'vel': 123, 'exchange': 'bitstamp'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 399, 'exchange': 'coinbase'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 1000, 'vel': 320, 'exchange': 'bitfinex'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 500, 'vel': 123, 'exchange': 'bitstamp'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 399, 'exchange': 'coinbase'}

###Ratio Mode

Setting **mode** to `ratio` will set the job order depending on the relative trade **velocities(vel)**, which are defined for each exchange/symbol as the number of new trades in a query per timestamp interval queried (`trades/hour`).

The `ratio` variable for a given trade job `j` is calculated as `max(among trade velocities) / velocity(trade job j)` rounded to the nearest integer, and determines how many loops take place between each ping `j`.

For example, `'ratio': 1` is run each loop while `'ratio': 5` would run every five loops.

Run cron class for a given total run `time` of 5 minutes (300s). 

    >> c.run(300, mode='ratio', log='yes')

    {'ratio': 1, 'symbol': 'btcusd', 'limit': 1000, 'exchange': 'bitfinex'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 500, 'exchange': 'bitstamp'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'exchange': 'coinbase'}
    {'ratio': 2, 'symbol': 'btcusd', 'limit': 1000, 'vel': 314, 'exchange': 'bitfinex'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 647, 'exchange': 'coinbase'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 647, 'exchange': 'coinbase'}
    {'ratio': 2, 'symbol': 'btcusd', 'limit': 1000, 'vel': 314, 'exchange': 'bitfinex'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 647, 'exchange': 'coinbase'}
    {'ratio': 5, 'symbol': 'btcusd', 'limit': 500, 'vel': 119, 'exchange': 'bitstamp'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 647, 'exchange': 'coinbase'}

Ratios are rebalanced each round and will change over time.

    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 2093, 'exchange': 'coinbase'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 2093, 'exchange': 'coinbase'}
    {'ratio': 7, 'symbol': 'btcusd', 'limit': 1000, 'vel': 309, 'exchange': 'bitfinex'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 2093, 'exchange': 'coinbase'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 2093, 'exchange': 'coinbase'}
    {'ratio': 16, 'symbol': 'btcusd', 'limit': 500, 'vel': 131, 'exchange': 'bitstamp'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 2093, 'exchange': 'coinbase'}

##Run price jobs

Using the `add_pjob` function you can add trade to **price** conversion jobs at a specific `freq`.   

    >> c.add_pjob('bitfinex','btcusd','2min')
    >> c.add_pjob('coinbase','btcusd','min')

A **price job** is only triggered after the current timestamp is after the `next` timestamp.

After a **price job** is triggered, the job is run each loop.

Run cron class for a given total run `time` of 5 minutes (300s). 

    >> c.run(300, mode='ratio', log='yes')

    {'start': 1426487160, 'symbol': 'btcusd', 'next': 1426487520, 'freq': '2min', 'exchange': 'bitfinex'}
    {'start': 1426487340, 'symbol': 'btcusd', 'next': 1426487520, 'freq': 'min', 'exchange': 'coinbase'}
    {'ratio': 2, 'symbol': 'btcusd', 'limit': 1000, 'vel': 293, 'exchange': 'bitfinex'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 684, 'exchange': 'coinbase'}
    {'start': 1426487160, 'symbol': 'btcusd', 'next': 1426487520, 'freq': '2min', 'exchange': 'bitfinex'}
    {'start': 1426487340, 'symbol': 'btcusd', 'next': 1426487520, 'freq': 'min', 'exchange': 'coinbase'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 684, 'exchange': 'coinbase'}
    {'start': 1426487160, 'symbol': 'btcusd', 'next': 1426487520, 'freq': '2min', 'exchange': 'bitfinex'}

Once a complete new **price** bar is created, a new `next` value is set and price jobs will wait for a new trigger.

    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 684, 'exchange': 'coinbase'}
    {'start': 1426487340, 'symbol': 'btcusd', 'next': 1426487520, 'freq': 'min', 'exchange': 'coinbase'}
    {'ratio': 3, 'symbol': 'btcusd', 'limit': 1000, 'vel': 292, 'exchange': 'bitfinex'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 748, 'exchange': 'coinbase'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 744, 'exchange': 'coinbase'}
    {'ratio': 1, 'symbol': 'btcusd', 'limit': 100, 'vel': 744, 'exchange': 'coinbase'}
    {'ratio': 3, 'symbol': 'btcusd', 'limit': 1000, 'vel': 292, 'exchange': 'bitfinex'}
    {'start': 1426487400, 'symbol': 'btcusd', 'next': 1426487580, 'freq': 'min', 'exchange': 'coinbase'}


