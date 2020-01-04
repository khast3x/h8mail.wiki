## Chasing mechanics


### What is Chasing

Chasing refers to automatically targeting new emails related to the initial target.  
Relationship between targets is typically when the breach source provider has breached emails from the same domain.  
You can also use hunter.io's free tier API key to get related emails.

### How is it done

When chasing is activated, h8mail will recursively call chasing functions on found data. The recursion is controlled using the `--chase` argument with a limit. 

### What do I need

The best way to benefit from this feature is by getting a free hunter.io key, as well as one of the breach services as [documented here](Using-APIs). 



## Chasing usage

### Standard
The standard chasing method relies on hunter.io results only. Pass the chasing search limit with `--chase LIMIT`:
```
$ h8mail -t john.smith@fcorp.com --chase 2 -k "hunterio:abc1234"
```

### Power-chasing

You can increase h8mail's scope of related emails by using `--power-chase`. This will tell h8mail to look for related emails from all the returned data, especially from breach service providers. This means you can also search for emails related to usernames, hashs, ips, re-used passwords and domains.

```
$ h8mail -t jsmith99 -q username -c h8mail_config.ini --chase 4 --power-chase
```

Since scylla's integration, chasing can be done using a simple domain search:  
```shell
$ h8mail -t fcorp.com -q domain --power-chase --chase 2
```

*Don't forget that purchased breach service keys will give greatly increase available data to perform this type of search.*