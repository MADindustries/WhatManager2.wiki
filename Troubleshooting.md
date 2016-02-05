This page will cover commonly-encountered issues and potential fixes for them.

### Errors when transcoding
#### `failed - Exception: Error uploading data to what.cd. Errors:` {no further info}
This may be solved by clearing the table `home_whatlogincache` in the database.

1. Open a MySQL shell and connect to the database from the command line:

    `mysql -u root -p what_manager2` (you will be prompted for your password)

2. The table is only one row, so you can either delete the row or truncate the whole table like so:
    
    `TRUNCATE TABLE home_whatlogincache;`

3. Exit the MySQL shell:
    
    `exit;`

#### `failed - AssertionError()`
Check the output from celery on the command line. You may see `assert source_samplerate >= 88200` - the source is marked as SACD on What but the sample rate is less than 88.2 kHz.