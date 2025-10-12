### 36. DNS-настройка и обслуживание


##### Описание домашнего задания
1. взять стенд https://github.com/erlong15/vagrant-bind 
добавить еще один сервер client2
завести в зоне dns.lab имена:
web1 - смотрит на клиент1
web2  смотрит на клиент2
завести еще одну зону newdns.lab
завести в ней запись
www - смотрит на обоих клиентов

2. настроить split-dns
клиент1 - видит обе зоны, но в зоне dns.lab только web1
клиент2 видит только dns.lab

Дополнительное задание
* настроить все без выключения selinux


#### Решение

Результатом выполнения домашенго задания является Vagrant файл, который средствами ansible  подготавливает следующий стенд:


|Назначение|Имя|IP адрес|
|----------|---|--------|
|Первичный DNS Сервер|ns1| 192.168.50.10|
|Дополнительный DNS Сервер| ns2| 192.168.50.11|
| |Клиентские  машины|
|Клиентская машина 1| Client| 192.168.50.15|
|Клиентская машина 2| Client2| 192.168.50.16|

#####  Проверка работы на клиентской машине 1

```bash 
[vagrant@client ~]$  ping www.newdns.lab
PING www.newdns.lab (192.168.50.15) 56(84) bytes of data.
64 bytes from client (192.168.50.15): icmp_seq=1 ttl=64 time=0.096 ms
64 bytes from client (192.168.50.15): icmp_seq=2 ttl=64 time=0.146 ms
64 bytes from client (192.168.50.15): icmp_seq=3 ttl=64 time=0.117 ms
64 bytes from client (192.168.50.15): icmp_seq=4 ttl=64 time=0.247 ms
64 bytes from client (192.168.50.15): icmp_seq=5 ttl=64 time=0.130 ms
64 bytes from client (192.168.50.15): icmp_seq=6 ttl=64 time=0.251 ms
64 bytes from client (192.168.50.15): icmp_seq=7 ttl=64 time=0.187 ms
^C
--- www.newdns.lab ping statistics ---
7 packets transmitted, 7 received, 0% packet loss, time 6012ms
rtt min/avg/max/mdev = 0.096/0.167/0.251/0.057 ms
[vagrant@client ~]$ ping web1.dns.lab
PING web1.dns.lab (192.168.50.15) 56(84) bytes of data.
64 bytes from client (192.168.50.15): icmp_seq=1 ttl=64 time=0.127 ms
64 bytes from client (192.168.50.15): icmp_seq=2 ttl=64 time=0.107 ms
64 bytes from client (192.168.50.15): icmp_seq=3 ttl=64 time=0.110 ms
64 bytes from client (192.168.50.15): icmp_seq=4 ttl=64 time=0.189 ms
64 bytes from client (192.168.50.15): icmp_seq=5 ttl=64 time=0.315 ms
^C
--- web1.dns.lab ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4050ms
rtt min/avg/max/mdev = 0.107/0.169/0.315/0.078 ms
[vagrant@client ~]$ ping web2.dns.lab
ping: web2.dns.lab: Name or service not known

vagrant@ns01 ~]$ sudo sestatus
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
Policy MLS status:              enabled
Policy deny_unknown status:     allowed
Memory protection checking:     actual (secure)
Max kernel policy version:      33
```

#####  Проверка работы на клиентской машине 2


```bash
[vagrant@client2 ~]$ ping web2.dns.lab
PING web2.dns.lab (192.168.50.16) 56(84) bytes of data.
64 bytes from client2 (192.168.50.16): icmp_seq=1 ttl=64 time=0.206 ms
64 bytes from client2 (192.168.50.16): icmp_seq=2 ttl=64 time=0.170 ms
64 bytes from client2 (192.168.50.16): icmp_seq=3 ttl=64 time=0.119 ms
^C
--- web2.dns.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2005ms
rtt min/avg/max/mdev = 0.119/0.165/0.206/0.035 ms
[vagrant@client2 ~]$ ping web1.dns.lab
PING web1.dns.lab (192.168.50.15) 56(84) bytes of data.
64 bytes from 192.168.50.15 (192.168.50.15): icmp_seq=1 ttl=64 time=1.36 ms
64 bytes from 192.168.50.15 (192.168.50.15): icmp_seq=2 ttl=64 time=0.716 ms
64 bytes from 192.168.50.15 (192.168.50.15): icmp_seq=3 ttl=64 time=0.597 ms
^C
--- web1.dns.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2006ms
rtt min/avg/max/mdev = 0.597/0.890/1.358/0.334 ms
[vagrant@client2 ~]$ ping www.newdns.lab
ping: www.newdns.lab: Name or service not known

[vagrant@ns02 ~]$ sestatus
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
Policy MLS status:              enabled
Policy deny_unknown status:     allowed
Memory protection checking:     actual (secure)
Max kernel policy version:      33

```
