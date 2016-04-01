/var/log# tail -f /var/log/syslog




apt-get install rsyslog

/etc/rsyslog.conf
/#provides UDP syslog reception
/$ModLoad imudp
/$UDPServerRun 514

添加
/#Cisco Syslog messages  
local2.debug    /var/log/cisco.log  
/$AllowedSender UDP, 127.0.0.1 , 192.168.24.101 
/#这里是你的cisco设备ip

service rsyslog stop 
service rsyslog start