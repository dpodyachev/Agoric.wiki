## Diversify tool for validator
![Demo of monit with Agoric](https://github.com/dpodyachev/Agoric/raw/main/monit1.png)
Monit is free open source software that helps to keep Agoric process. Monit can restart service when Agoric not responding or that have crashed. I used systemd and daemontools before but with Monit I can control Agoric on old system where no systemd.

In this article, I'll show how to install and configure Monit to control process and improve node uptime. It is really work as simple alert system and simplified for beginners.

## Install
<table>
  <tr>
    <td colspan="2">To install, run the command on the server</td>
  </tr>
  <tr>
    <td>Centos 7-8</td>
    <td>Debian or Ubuntu</td>
  </tr>
  <tr>
    <td>
<pre>yum install epel-release
yum update
yum install monit
systemctl enable monit
systemctl start monit</pre>
    </td>
    <td>
apt-get install monit
    </td>
  </tr>
  <tr>
    <td colspan="2">
Recommended configuration file /etc/monit/monitrc:<br>

set daemon 15<br>
  with start delay 320<br>
<br>
set logfile   /var/log/monit.log<br>
set idfile    /var/lib/monit/id<br>
set statefile /var/lib/monit/state<br>
<br>
set httpd port <b>8812</b> and<br>
  use address localhost<br>
  allow localhost<br>
  allow admin:AgoricPaSSword # require user 'admin' with password 'AgoricPaSSword'<br>
  include /etc/monit/conf.d/*<br>
<br>
check process agoric.pid with pidfile /var/run/agoric.pid<br>
    start program = "/bin/sh -c 'ulimit -n 65536; OTEL_EXPORTER_PROMETHEUS_PORT=9464 GOROOT=/usr/local/go GOPATH=$HOME/go GO111MODULE=on PATH=$PATH:/usr/local/go/bin:$HOME/go/bin $HOME/go/bin/ag-chain-cosmos start --log_level=panic --rpc.laddr tcp://127.0.0.1:26657 ; pidof node >/var/run/agoric.pid'"<br>
    stop program = "/bin/sh -c 'kill `cat /var/run/agoric.pid`'"<br>
<br>
or<br>
    start program = "systemctl start ag-chain-cosmos"<br>
    stop program = "systemctl stop ag-chain-cosmos"<br>
<br>
Restart monit to apply changes:<br>
systemctl daemon-reload; systemctl restart monit<br>
or<br>
/etc/init.d/monit restart<br>
    </td>
  </tr>
</table>

Commands help:
<p>monit reload — reload configuration files
<p>monit summary — short information
<p>monit start agoric — start Agoric
<p>monit stop agoric — stop Agoric
<p>monit restart agoric — restart Agoric
<p>
<p>systemctl start monit
<p>systemctl status monit

<br>
<hr>
<p>
<b>WEB monitoring available on port 8812<br><a href=http://217.73.86.206:8812/>my monit</a> for example</b><br>
I used mail server for alert:<br>
set mailserver your.mail.server<br>
set alert your.mail.address<br>
or webhook for telegram bot

<p><hr>
Alternative monitor https://github.com/SimplyVC/panic very "active" and spam with RPC errors which happens.
Panic with Agoric https://cremonafran.medium.com/how-to-monitor-your-agoric-node-using-panic-1afcf896b1c3
https://www.rainmeter.net/ for https://github.com/NodesGuru/agoric-monitor
