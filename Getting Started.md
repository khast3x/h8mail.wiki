## Getting Started

### Install


h8mail 2.0 only requires the python `requests` module to run.


**To install h8mail, run this command in your terminal:**  
```bash
$ pip3 install h8mail
```

### Update

```bash
$ pip3 install --upgrade h8mail
```

Use `--user` at the end if getting a permission message from pip


## Usage

Query for a single target

```bash
$ h8mail -t target@example.com
```

Query for list of targets, indicate config file for API keys, output to `pwned_targets.csv`
```bash
$ h8mail -t targets.txt -c config.ini -o pwned_targets.csv
```

Search every .gz file for targets found in targets.txt locally

```bash
$ h8mail -t targets.txt -gz /tmp/Collection1/ -sk
```


## What's next

* [Read more about targeting emails with examples](Targeting-Basics)
* [Targeting usernames, IPs, hashs, reused passwords and domain names](Targeting-Beyond-Email)
* [Using locally available breaches with h8mail](Local-Search)
* [Increasing **:zap:search power:zap:** with APIs](Using-APIs)

Or milder but still important:
* [Detailed Install](Install)
* [Troubleshooting](Troubleshooting)
* [Saving Results](Saving-Results)

____

Be sure to check out the pages on the sidebar for further documentation!  
