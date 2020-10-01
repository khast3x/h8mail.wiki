
### Requirements

h8mail 2.0 only requires the python `requests` module to run.  
h8mail requires python 3.6 or higher. Use `python --version` to know which version you are running.

### Stable release (best)

**To install h8mail, run this command in your terminal:**  
```bash
$ pip3 install h8mail
```

**And that's basically it**.  
This is the preferred method to install h8mail, as it will always install the most recent stable release.

*Please note*:  
If you don't have [`pip`](https://pip.pypa.io) installed, this [Python installation guide](http://docs.python-guide.org/en/latest/starting/installation/) can guide
you through the process.  
For troubleshooting, check the [Troubleshooting](Troubleshooting) section.

[![h8mail-install.gif](https://i.postimg.cc/Vs9vznN3/h8mail-install.gif)](https://postimg.cc/c6H0mKwm)
*The above illustration showcases installing h8mail using `--user`*

____

### From sources

The sources for h8mail can be downloaded from the [Github repo](https://github.com/khast3x/h8mail).

You can either clone the public repository:

```bash
$ git clone git://github.com/khast3x/h8mail
```
Or download the [tarball](https://github.com/khast3x/h8mail/tarball/master):

```bash
$ curl  -OL https://github.com/khast3x/h8mail/tarball/master
```
Next, decompress the downloaded archive.  
Once you have a copy of the source, you can install it with:

```bash
$ cd h8mail/
$ python3 setup.py install
$ h8mail -h
```

Or just running it as a module:
```bash
$ cd h8mail/
$ python3 -m h8mail -h
```
_____

### Docker

```bash
$ docker run -ti kh4st3x00/h8mail -h
$ docker run -ti kh4st3x00/h8mail -t john.smith@fcorp.com
```

### Update

```bash
$ pip3 install --upgrade h8mail
```

Use `--user` at the end if getting a permission message from pip