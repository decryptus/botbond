# botbond

This version requires Python 2 and is not compatible with Python 3. Python 2 is
end-of-life; a Python 3 port is planned, not yet available. See the
[porting plan](https://github.com/decryptus/botbond/blob/master/docs/python3-port.md) for progress and validation criteria.

botbond is a daemon that relays messages between Slack and HipChat rooms.

## Installation

Use a Python 2.7 interpreter. Releases published on PyPI up to 0.18 do not
declare this restriction, so pip running on Python 3 would install a package
that cannot run.

```sh
python2 -m pip install botbond
```

## Configuration

Copy [etc/botbond/botbond.yml.example](etc/botbond/botbond.yml.example) to
`/etc/botbond/botbond.yml` (default `-c` path) and declare your HipChat and
Slack rooms, tokens and the rooms each one relays to.

## Running daemon

`botbond -c <conffile> -p <pidfile> --logfile <logfile>`

## Running foreground

`botbond -f -c <conffile> -p <pidfile> --logfile <logfile>`
