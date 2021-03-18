## Deployment

### Latest Version

Version: 2021-03-16

https://raw.githubusercontent.com/wiki/mogproject/u-cs6963-sp21/releases/linux/yo-2021-03-16

### Instruction

On a CADE machine:

```
$ wget https://raw.githubusercontent.com/wiki/mogproject/u-cs6963-sp21/releases/linux/yo-2021-03-16
$ md5sum yo-2021-03-16
c20b549612df84719f4dea4f2fffde86  yo-2021-03-16
$ chmod +x ./yo-2021-03-16
$ ./yo-2021-03-16 --help
Usage: yo-2021-03-16 [--seed <seed>] [--timeout <timeout>] [--depth <depth>]

  seed    : seed of the pseudo random number generator (default:None)
  timeout : timeout for each move in seconds (default:10)
  depth   : maximum search depth (default:None)
```
