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

### Docker

```bash
$ docker run -ti kh4st3x00/h8mail -h
```


## Usage

* Query for a single target

```bash
$ h8mail -t target@example.com
```

* Query for list of targets, indicate config file for API keys, output to `pwned_targets.csv`
```bash
$ h8mail -t targets.txt -c config.ini -o pwned_targets.csv
```

* Search every .gz file for targets found in targets.txt locally

```bash
$ h8mail -t targets.txt -gz /tmp/Collection1/ -sk
```


## What's next

:arrow_right: You can read more about targeting emails with examples [here](Targeting-Basics).  
:arrow_right: Targeting usernames, IPs, hashs, reused passwords and domain names can be found [here](Targeting-Beyond-Email).   
:arrow_right: Using locally available breaches with h8mail can be found [here](Local-Search).  
:zap: Increasing search power with APIs can be found [here](todo).

____

Be sure to check out the pages on the sidebar for further documentation!  
