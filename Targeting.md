*h8mail was initially developed to target emails, as the name suggests.  
Many features have since been added, making h8mail's targeting scope very large.*  

*h8mail can still target emails, but can also look for usernames, IPs, hashs, re-used passwords and even domain names.  
Furthermore, h8mail can parse local files and remote URLs to find emails.*


## Table of Content

- [Targeting basics](#Targeting-basics)
  - [CLI](#CLI)
  - [Files and folders](#Files-and-folders)
  - [URLs](#URLs)
- [Targeting data with custom queries](#Targeting-data-with-custom-queries)
  - [Available data to query](#Available-data-to-query)
  - [Source providers - emails only](#Source-providers---emails-only)
  - [Source providers - custom queries](#Source-providers---custom-queries)
  - [Using custom queries](#Using-custom-queries)

## Targeting basics

h8mail is very flexible with finding emails. Since h8mail uses [regular expressions](https://en.wikipedia.org/wiki/Regular_expression) to catch emails, you can target documents or html pages. h8mail will efficiently look for email patterns to target.

### CLI

* The simplest way to target an email is with `-t`:  
```shell
> h8mail -t john.smith@gmail.com
```

* You can add multiple targets in a single run:
```shell
> h8mail -t john.smith@gmail.com alice.smith@gmail.com
```

### Files and folders

* You can tell h8mail to look for emails in files:
```shell
> h8mail -t my_targets.txt more_targets.html
```

* And even folders. This includes globing (*):
```shell
> h8mail -t crawled_website/ 
> h8mail -t data_dump/*.sql data_dump/*.html
```

### URLs

h8mail can search for email patterns in web pages, and automatically target them. h8mail can target URLs from the command line directly, or from files and folders, with one URL per line.  
Such as:
```shell
> h8mail -u evilcorp.com/contacts
> h8mail -u my_extracted_urls.txt
```


## Targeting beyond emails

*This section covers search operators with h8mail's custom queries. You can specify your data type with the *custom query* option `-q` or `--custom-query`.*

### Available data to query

h8mail can perform lookups on various data types.  
This includes:  
* email (default)
* username
* hash
* IP
* domain
* password

By default, h8mail will search for emails, using emailrep.io, hunter.io and scylla.sh.

### Source providers - emails only

Adding API keys from additional API services will further enrich your results.

Some APIs only work for emails. This is the case for:
* emailrep.io
* hunter.io
* haveibeenpwned.com (HIBP)

### Source providers - custom queries

The rest of the included APIs support different types of data to target.
This includes:
* weleakinfo.com
* leak-lookup.com
* snusbase.com
* scylla.sh (default)

Here is the full list of the supported queries by API provider (excluding the email-only APIs):

|            |      username      |       domain       |        hash        |      password      |         ip         |
|------------|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|
| WeLeakInfo | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| LeakLookup | :white_check_mark: | :white_check_mark: |                    | :white_check_mark: | :white_check_mark: |
| Snusbase   | :white_check_mark: |                    | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Scylla.sh  | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |

### Using custom queries

 You can specify your data type with the *custom query* option `-q` or `--custom-query`. This tells h8mail to skip email pattern recognition when targeting (similar to `--loose`).

Custom queries are used when querying remote providers.  
When looking for custom data from [local file searching](todo), use the `--loose` option instead.   

* Searching for the username 'jsmith99' using default scylla.sh API:
```shell
> h8mail -t jsmith99 -q username
```

* Searching for hashs from a file (one per line), with additional API keys from the [h8mail configuration file](todo).
```shell
> h8mail -t my_hashs.txt -q hash -c h8mail_config.ini
```

* Searching for all breached emails for a domain name:
```shell
> h8mail -t evilcorp.com -q domain
```