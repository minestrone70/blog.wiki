a me questo approccio serve a poco. lo stato non sarebbe attendibile in una situazione in cui la lampada la si può accendere anche in un altro modo
  
```- platform: command_line
    scan_interval: 2
    switches:
      lampadina:
        command_on: '/usr/bin/curl -Ss "http://192.168.X.X/relay/0?turn=on" >>/tmp/foo 2>&1'
        command_off: '/usr/bin/curl -Ss "http://192.168.X.X/relay/0?turn=off" >>/tmp/foo 2>&1'
        command_state: '/usr/bin/curl -Ss "http://192.168.X.X/relay/0" 2>>/tmp/foo | grep ison.:true'```