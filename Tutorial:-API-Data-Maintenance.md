#Tutorial - API Data Maintenance

Automated data maintenance on SQL servers can be performed using the `cron` class.

The `cron` class will loop over a series of jobs using a schedule.

**Job types**
- `trades` - ping exchange API and insert data into SQL database
- `price` - Pull trade history data from SQL, convert to price history, and insert into SQL database
 

###**Create `cron` script**

`cron` class is designed to keep you SQL servers up to date without wasting resources.

    >> import bitquant as bq
    >> c = bq.cron()

Use `add_job` to add `trades` api ping or `price` conversion job.

`trade` job will ping exchange for trade history every 2 min (120s).

    >> c.add_job('bitfinex','btcusd','trades',limit=5000,hard_time=120)

`price` job will convert trade history to price history for 'h' and 'min' frequencies.

    >> c.add_job('bitfinex','btcusd','price',freq='h')
    >> c.add_job('bitfinex','btcusd','price',freq='min',hard_time=60)

Run cron class for a given second `interval` (total run time). 

For example if you were running a [cron job](http://www.thesitewizard.com/general/set-cron-job.shtml) on a script with a 30 min interval, you would run:

    >> c.run(1800, log='yes')

With `log` set to 'yes', the script will output the **schedule** on each loop. 

###**cron `schedule`**

For the first run, the script will run each job once and then produce a complete **schedule**.      

    ----Current Timestamp: 1424756396.25 -------
    Next job: 59.7510430813 seconds

       exchange  symbol     job freq        next hard_time limit since  \
    2  bitfinex  btcusd   price  min  1424756456        60               
    0  bitfinex  btcusd  trades       1424756511       120  1000         
    1  bitfinex  btcusd   price    h  1424757605                         

- The `next` column displays the UNIX timestamp of then next job.
- Jobs with a `hard_time` will run every x amount of seconds.
- `hard_time` must be set for **trades** jobs (_for now_). 
- If not set for **price** jobs, **schedule** is set for the next available bar depending on `freq`

Between jobs, `time.sleep()` is run to cut off CPU usage.

After each job, `next` is set and the **schedule** is sorted for next loop.

###**`start`** feature

- `start` determines the start time of the SQL data request for the trade history data.

- It is set after each job to minimize the size of the data returned for the `trades_to_price` conversion.

**_note: this will not output on `cron.run(log='yes')`_**

_Schedule_

             start  period    job
     2  1424756640      60  price

_Data from trades to price conversion_

                         symbol   timestamp  source  
    date                                             
    2015-02-24 05:45:00  btcusd  1424756700  trades  
    2015-02-24 05:46:00  btcusd  1424756760  trades 
