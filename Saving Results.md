You can save results as a CSV file using `-o` or `--output`.

### Saved results

h8mail saves the results using three columns:
* **Target**: the input data fed as target
* **Type** : Field type found or returned by an API
* **Data** : The result


Since the results are saved linearly, the results are saved in this order:
* Username
* Related emails
* Password
* Hash
* Hash+Salt
* Source


### Typical output

A typical saved output looks like:

```
Target,Type,Data
john.smith@fcorp.com,EMAILREP_LEAKS,103 leaked credentials
john.smith@fcorp.com,EMAILREP_SOCIAL,spotify
john.smith@fcorp.com,EMAILREP_SOCIAL,lastfm
john.smith@fcorp.com,EMAILREP_SOCIAL,aboutme
john.smith@fcorp.com,EMAILREP_SOCIAL,twitter
john.smith@fcorp.com,EMAILREP_SOCIAL,vimeo
john.smith@fcorp.com,EMAILREP_SOCIAL,foursquare
john.smith@fcorp.com,EMAILREP_SOCIAL,pinterest
john.smith@fcorp.com,EMAILREP_LASTSN,10/16/2019
john.smith@fcorp.com,SCYLLA_SOURCE,dropbox.com
john.smith@fcorp.com,SCYLLA_HASH,$2a$08$ShCxlYnVxSD8Mz1SP8aEY.SCAABhnfOEe4TxJoy49SvMVw9wnWZrG
john.smith@fcorp.com,SCYLLA_HASH,$826y4$31226$dObW2ZfieZ3Dbgex4N0zcRci2Y4T1h8m7Z7TfI6waY2ucX950db/3/w.FmIZ8r/yAhq1n7EmdNpfZhm
john.smith@fcorp.com,SCYLLA_HASHSALT,1adf9d4a3f9d5f59e33acf3892af6bff
john.smith@fcorp.com,SCYLLA_PASSWORD,john.smith@fcorp.com
john.smith@fcorp.com,SCYLLA_USERNAME,1645673
john.smith@fcorp.com,SCYLLA_HASH,$826y4$31226$dObW2ZfieZ3Dbgex4N0zcRci2Y4T1h8m7Z7TfI6waY2ucX950db/3/w.FmIZ8r/yAhq1n7EmdNpfZhm
john.smith@fcorp.com,SCYLLA_HASHSALT,1adf9d4a3f9d5f59e33acf3892af6bff
john.smith@fcorp.com,SCYLLA_PASSWORD,john.smith@fcorp.com
john.smith@fcorp.com,SCYLLA_USERNAME,1645673
john.smith@fcorp.com,SCYLLA_SOURCE,exploit.in
john.smith@fcorp.com,SCYLLA_PASSWORD,12032003
john.smith@fcorp.com,SCYLLA_SOURCE,exploit.in
john.smith@fcorp.com,SCYLLA_PASSWORD,877279
john.smith@fcorp.com,SCYLLA_SOURCE,exploit.in
john.smith@fcorp.com,SCYLLA_PASSWORD,45993333
john.smith@fcorp.com,SCYLLA_SOURCE,exploit.in
john.smith@fcorp.com,SCYLLA_PASSWORD,looking999
john.smith@fcorp.com,SCYLLA_SOURCE,exploit.in
john.smith@fcorp.com,SCYLLA_PASSWORD,josito2x

```