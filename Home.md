## Deployment

### Latest Version

Version: 2021-03-18 (12,668,728 bytes)

https://raw.githubusercontent.com/wiki/mogproject/u-cs6963-sp21/releases/linux/yo-2021-03-18

### Setup Instructions

On a CADE machine:

```
$ wget https://raw.githubusercontent.com/wiki/mogproject/u-cs6963-sp21/releases/linux/yo-2021-03-18
$ md5sum yo-2021-03-18
b7817f4c9e68092464db5a257645ffa8  ./santorini/bin/yo-2021-03-18
$ chmod +x ./yo-2021-03-18
$ ./yo-2021-03-18 --help
Usage: yo-2021-03-18 [--seed <seed>] [--timeout <timeout>] [--depth <depth>]

  seed    : seed of the pseudo random number generator (default:None)
  timeout : timeout for each move in seconds (default:10)
  depth   : maximum search depth (default:None)
```

Note: The actual default timeout is 30 seconds. The usage is a lie.