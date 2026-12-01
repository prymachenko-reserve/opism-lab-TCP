# Лабораторна робота 3. Транспортний рівень

| Поле | Значення |
|---|---|
| ПІБ | Примаченко Ксенія Анатоліївна |
| Група | КБЗІ-2.02 |
| Ідентифікатор | cs-202-20 |
| Дата виконання | 01.12.2026 |
| Середовище | GitHub Codespaces |
| Рядок `tcp_congestion_control` з виводу `up.sh` | cs-202-20  tcp_congestion_control=cubic |
| Версія ядра | 6.8.0-1070-azure |

## Параметри варіанта

<!-- Переписати з картки stand/cards/<id>.md. -->

| Параметр | Значення |
|---|---|
| Ваш вузол (IP) | `srv.cs-202-20.lab` (`10.53.0.80`) |
| Порти для діагностики | `20014`, `20011`, `20016`, `20018`, `20012` |
| Порт iperf3 | `5201` (змінна `$IPERF_PORT`) |
| Вікно для завдання 5, байт | `131072` байтів |
| Втрати для завдання 6 | `2%` |

<!-- Якщо стенд перезапускався під час роботи, вказати, після якого завдання. -->

## Завдання 1. Порти і встановлення з'єднання

Вивід кроку 1.1:

```
root@cs-202-20:/lab/work# sysctl net.ipv4.ip_local_port_range 
net.ipv4.ip_local_port_range = 32768    60999
root@cs-202-20:/lab/work# curl -s --limit-rate 200k -o /dev/null http://srv.cs-202-20.lab/big.bin &
[3] 73
[1]   Done                    curl -s --limit-rate 200k -o /dev/null http://$SRV/big.bin
[2]   Done                    curl -s --limit-rate 200k -o /dev/null http://$SRV/big.bin
root@cs-202-20:/lab/work# curl -s --limit-rate 200k -o /dev/null http://srv.cs-202-20.lab/big.bin &
[4] 75
root@cs-202-20:/lab/work# sleep 1; ss -tn dst 10.53.0.80; kill %1 %2
State            Recv-Q            Send-Q                       Local Address:Port                          Peer Address:Port            Process            
ESTAB            177704            0                                10.53.1.1:44944                           10.53.0.80:80                                 
ESTAB            131456            0                                10.53.1.1:47134                           10.53.0.80:80                                 
bash: kill: %1: no such job
bash: kill: %2: no such job
```

| З'єднання | Адреса клієнта | Порт клієнта | Адреса сервера | Порт сервера |
|---|---|---|---|---|
| 1 | 10.53.1.1 | 44944 | 10.53.0.80 | 	80 |
| 2 | 10.53.1.1 | 47134 | 10.53.0.80 | 	80 |

Вивід кроку 1.2:

```
root@cs-202-20:/lab/work# cd /lab/work
timeout 5 tcpdump -ni eth0 -S -ttt 'host 10.53.0.80 and tcp port 80' > t1.txt 2>/dev/null &
sleep 1
curl -s -o /dev/null -w 'connect=%{time_connect} starttransfer=%{time_starttransfer} total=%{time_total}\n' http://10.53.0.80/small.txt
wait; sed -E 's/, options \[[^]]*\]//' t1.txt
[1] 79
connect=0.020207 starttransfer=0.040660 total=0.040740
[1]+  Exit 124                timeout 5 tcpdump -ni eth0 -S -ttt 'host 10.53.0.80 and tcp port 80' > t1.txt 2> /dev/null
 00:00:00.000000 IP 10.53.1.1.50588 > 10.53.0.80.80: Flags [S], seq 548392069, win 64240, length 0
 00:00:00.000066 IP 10.53.0.80.80 > 10.53.1.1.50588: Flags [S.], seq 2978439145, ack 548392070, win 65160, length 0
 00:00:00.020059 IP 10.53.1.1.50588 > 10.53.0.80.80: Flags [.], ack 2978439146, win 502, length 0
 00:00:00.000083 IP 10.53.1.1.50588 > 10.53.0.80.80: Flags [P.], seq 548392070:548392152, ack 2978439146, win 502, length 82: HTTP: GET /small.txt HTTP/1.1
 00:00:00.000027 IP 10.53.0.80.80 > 10.53.1.1.50588: Flags [.], ack 548392152, win 509, length 0
 00:00:00.000285 IP 10.53.0.80.80 > 10.53.1.1.50588: Flags [P.], seq 2978439146:2978439410, ack 548392152, win 509, length 264: HTTP: HTTP/1.1 200 OK
 00:00:00.020043 IP 10.53.1.1.50588 > 10.53.0.80.80: Flags [.], ack 2978439410, win 501, length 0
 00:00:00.000352 IP 10.53.1.1.50588 > 10.53.0.80.80: Flags [F.], seq 548392152, ack 2978439410, win 501, length 0
 00:00:00.000120 IP 10.53.0.80.80 > 10.53.1.1.50588: Flags [F.], seq 2978439410, ack 548392153, win 509, length 0
 00:00:00.020021 IP 10.53.1.1.50588 > 10.53.0.80.80: Flags [.], ack 2978439411, win 501, length 0

```

<!-- Один рядок на кожен рядок дампу 1.2. Відносний номер = абсолютний номер мінус початковий номер послідовності тієї сторони, яка надіслала сегмент. Напрям: К→С або С→К. -->

| № | Напрям | Прапорці | `seq` (відносний) | `ack` (відносний) | `length` |
|---|---|---|---|---|---|
| 1 | Клієнт - Сервер | SYN | 0 | - | 0 |
| 2 | Сервер - Клієнт | SYN, ACK | 0 | 1 | 0 |
| 3 | Клієнт - Сервер | ACK | 1 | 1 | 0 |
| 4 | Клієнт - Сервер | PSH, ACK | 1 | 1 | 82 |
| 5 | Сервер - Клієнт | ACK | 1 | 83 | 0 |
| 6 | Сервер - Клієнт | PSH, ACK | 1 | 83 | 264 |
| 7 | Клієнт - Сервер | ACK | 83 | 265 | 0 |
| 8 | Клієнт - Сервер | FIN, ACK | 83 | 265 | 0 |
| 9 | Сервер - Клієнт | FIN, ACK | 265 | 84 | 0 |
| 10 | Клієнт - Сервер | ACK | 84 | 265 | 0 |

| Показник | Значення |
|---|---|
| RTT за значенням `connect`, мс | 20,207 |
| Інтервал між рядками 1 і 2 дампу, мс | 0,066 |
| `starttransfer`, мс, і скільки це RTT | 40,660 мс = 2,01 RTT |
| Хто першим надіслав FIN | Клієнт (10.53.1.1) |

1. Чому `ack` у другому сегменті більший за `seq` першого сегмента на 1, хоча перший сегмент не містить даних?
Прапорець SYN займає один номер у просторі номерів послідовності. Поле ack містить номер наступного очікуваного байта, тому дорівнює seq + 1 . Так SYN підтверджується явно і за потреби може бути надісланий повторно.
2. Значення `connect` відповідає затримці стенда, а інтервал між рядками 1 і 2 дампу майже нульовий. Де саме в контейнері `tcpdump` бачить вихідний сегмент і як це пояснює розбіжність?
`tcpdump` бачить вихідний сегмент на інтерфейсі eth0 вже після черги дисципліни `netem`, перед передаванням драйверу. Затримку стенд додає в цій черзі на виході вузла. SYN потрапляє в дамп, коли затримка вже минула, тому SYN-ACK приходить майже одразу (0,066 мс). connect вимірює застосунок від початку з'єднання, тож затримка в черзі входить у це значення (20,207 мс). Це видно й у рядку 3: ACK з'являється в дампі через 20 мс після SYN-ACK, бо чекав у тій самій черзі.
3. Який з двох портів з'єднання 1.1 є тимчасовим? Чи може сервер одночасно мати два з'єднання з вашим вузлом на тому самому своєму порту і чому?
Тимчасовий порт клієнтський (44944 у першому з'єднанні), порт 80 порт сервера. Сервер може мати одночасно багато з'єднань на порту 80 з одним вузлом, бо з'єднання визначається четвіркою "адреса клієнта, порт клієнта, адреса сервера, порт сервера". У двох з'єднань відрізняються порти клієнта (44944 і 47134).

## Завдання 2. Закриття з'єднання і стан TIME_WAIT

Вивід кроків 2.1 і 2.2:

```
oot@cs-202-20:/lab/work# for i in $(seq 20); do curl -s -o /dev/null http://$SRV/; done
ss -tan state time-wait '( dport = :80 )' | tail -n +2 | wc -l
for i in $(seq 20); do curl -s -o /dev/null http://$SRV:8080/; done
ss -tan state time-wait '( dport = :8080 )' | tail -n +2 | wc -l
19
0
root@cs-202-20:/lab/work# timeout 4 tcpdump -ni eth0 -S 'host 10.53.0.80 and tcp[tcpflags] & (tcp-fin|tcp-rst) != 0' > t2.txt 2>/dev/null &
sleep 1; curl -s -o /dev/null http://$SRV/; curl -s -o /dev/null http://$SRV:8080/; wait
sed -E 's/, options \[[^]]*\]//' t2.txt
curl -sv http://$SRV:8080/ 2>&1 | grep -E '^< |Closing|left intact'
[1] 172
[1]+  Exit 124                timeout 4 tcpdump -ni eth0 -S 'host 10.53.0.80 and tcp[tcpflags] & (tcp-fin|tcp-rst) != 0' > t2.txt 2> /dev/null
15:02:22.115145 IP 10.53.1.1.49208 > 10.53.0.80.80: Flags [F.], seq 3860682518, ack 3676508499, win 501, length 0
15:02:22.115205 IP 10.53.0.80.80 > 10.53.1.1.49208: Flags [F.], seq 3676508499, ack 3860682519, win 509, length 0
15:02:22.163187 IP 10.53.0.80.8080 > 10.53.1.1.43206: Flags [F.], seq 3874451325, ack 1791518413, win 509, length 0
15:02:22.183256 IP 10.53.1.1.43206 > 10.53.0.80.8080: Flags [F.], seq 1791518413, ack 3874451326, win 502, length 0

< HTTP/1.0 200 OK
< Content-Type: text/plain
< 
* Closing connection
root@cs-202-20:/lab/work# ss -tan state time-wait '( dport = :80 )' | tail -n +2 | wc -l 
U=http://$SRV/
curl -s -w '%{num_connects} ' $(for i in $(seq 20); do echo "-o /dev/null $U"; done); echo
ss -tan state time-wait '( dport = :80 )' | tail -n +2 | wc -l
1
1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
1
root@cs-202-20:/lab/work# for i in 1 2 3 4 5 6; do
  curl -sS -o /dev/null --local-port 40100-40104 -w "local port %{local_port}\n" http://$SRV/ 2>&1
done
ss -tano state time-wait '( sport >= :40100 and sport <= :40104 )'
local port 40100
local port 40101
local port 40102
local port 40103
local port 40104
curl: (45) bind failed with errno 98: Address already in use
local port 0
Recv-Q            Send-Q                       Local Address:Port                         Peer Address:Port            Process                              
0                 0                                10.53.1.1:40104                          10.53.0.80:80               timer:(timewait,59sec,0)            
0                 0                                10.53.1.1:40102                          10.53.0.80:80               timer:(timewait,59sec,0)            
0                 0                                10.53.1.1:40101                          10.53.0.80:80               timer:(timewait,59sec,0)            
0                 0                                10.53.1.1:40103                          10.53.0.80:80               timer:(timewait,59sec,0)            
0                 0                                10.53.1.1:40100                          10.53.0.80:80               timer:(timewait,59sec,0)            
root@cs-202-20:/lab/work# sleep 70
curl -sS -o /dev/null --local-port 40100-40104 -w "local port %{local_port}\n" http://$SRV/
local port 40100
```

Вивід кроків 2.3–2.5:

```
root@cs-202-20:/lab/work# ss -tan state time-wait '( dport = :80 )' | tail -n +2 | wc -l
U=http://$SRV/
curl -s -H 'Connection: close'  \
-w '%{num_connects} '  \
$(for i in $(seq 20); do echo "-o /dev/null $U"; done); echo
ss -tan state time-wait '( dport = :80 )' | tail -n +2 | wc -l
0
1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 
0
root@cs-202-20:/lab/work# for i in 1 2 3 4 5 6; do                                           
  curl -sS -o /dev/null --local-port 40100-40104 -w "local port %{local_port}\n" http://$SRV/ 2>&1
done
ss -tano state time-wait '( sport >= :40100 and sport <= :40104 )'
local port 40101
local port 40102
local port 40103
local port 40104
curl: (45) bind failed with errno 98: Address already in use
local port 0
curl: (45) bind failed with errno 98: Address already in use
local port 0
Recv-Q         Send-Q                   Local Address:Port                    Peer Address:Port         Process                           
0              0                            10.53.1.1:40101                     10.53.0.80:80            timer:(timewait,59sec,0)         
0              0                            10.53.1.1:40103                     10.53.0.80:80            timer:(timewait,59sec,0)         
0              0                            10.53.1.1:40104                     10.53.0.80:80            timer:(timewait,59sec,0)         
0              0                            10.53.1.1:40102                     10.53.0.80:80            timer:(timewait,59sec,0)         
0              0                            10.53.1.1:40100                     10.53.0.80:80            timer:(timewait,13sec,0)
root@cs-202-20:/lab/work# sleep 70
curl -sS -o /dev/null --local-port 40100-40104 -w "local port %{local_port}\n" http://$SRV/
local port 40100
```

| Показник | Порт 80 | Порт 8080 |
|---|---|---|
| Кількість `TIME_WAIT` на вашому вузлі після 20 запитів | 19 | 0 |
| Хто першим надіслав FIN | Клієнт (10.53.1.1) | Сервер (10.53.0.80) |
| Як клієнт визначає кінець відповіді | За заголовком Content-Length | За закриттям TCP-з'єднання (FIN) |

| Показник | Значення |
|---|---|
| `num_connects` для 20 запитів однією командою (крок 2.3) | 20 значень 1 |
| Приріст `TIME_WAIT` у кроці 2.3 | Було 0, залишилося 0) |
| Помилка шостого запиту в кроці 2.4 | 	curl: (45) bind failed with errno 98: Address already in use |
| Значення таймера `timewait` у кроці 2.4 | 59 секунд |
| Результат кроку 2.5 | Після очікування 70 секунд запит успішний, використано порт 40100 |

1. Чому після запитів до порту 8080 на вашому вузлі немає з'єднань у стані `TIME_WAIT`? На якому вузлі вони є?
Стан TIME_WAIT виникає на тій стороні, яка першою надіслала FIN. На порту 8080 з'єднання першим закриває сервер, тому TIME_WAIT залишається на вузлі srv (10.53.0.80). Клієнт виконує пасивне закриття.
2. У ситуації 2 з лекції помилка має текст `Cannot assign requested address`, у кроці 2.4 — `Address already in use`. Причина в обох випадках однакова. Чим тоді пояснюється різниця в тексті? Підказка: порівняйте, хто обирає локальний порт.
Локальний порт обирає ядро під час connect(). Коли вільних портів для цієї адреси й порту призначення немає, повертається EADDRNOTAVAIL (Cannot assign requested address). У кроці 2.4 порт обирає curl (ключ --local-port) і прив'язує сокет викликом bind() ще до connect(). Усі порти 40100–40104 зайняті з'єднаннями в TIME_WAIT, тому bind() повертає EADDRINUSE (errno 98, Address already in use).
3. Розрахуйте найбільшу сталу частоту нових з'єднань до порту 80 сервера, якщо клієнт використовує весь діапазон з кроку 1.1, а з'єднання закриває першим.
Кількість портів: 60999 − 32768 + 1 = 28232. Кожен порт після закриття зайнятий у TIME_WAIT 60 с. Найбільша стала частота: 28232 / 60 = 470 нових з'єднань за секунду з однієї адреси клієнта до однієї пари "адреса сервера, порт 80".
4. Як зміниться відповідь на питання 3 після переходу на один `curl` з багатьма запитами, як у кроці 2.3?
Межа 470 за секунду стосується нових з'єднань, а не запитів. Один curl надсилає всі запити через одне постійне з'єднання (1 і далі нулі в num_connects), тому займає один порт, а TIME_WAIT не накопичується. Частота запитів більше не обмежена кількістю портів. Її визначають RTT, кількість паралельних з'єднань і продуктивність сервера.

## Завдання 3. Діагностика відмов

Вивід кроку 3.1:

```
root@cs-202-20:/lab/work# cd /lab/work
P="20014 20011 20016 20018 20012"
timeout 40 tcpdump -ni eth0 -w t3.pcap 'host 10.53.0.80 and (tcp or icmp)' 2>/dev/null &
sleep 1
for p in $P; do
  echo "=== $p"
  curl -sS -o /dev/null --connect-timeout 5 -m 8 -d 'order=42' \
    -w 'connect=%{time_connect} total=%{time_total} code=%{http_code}\n' http://$SRV:$p/ 2>&1
done
wait
[1] 45
=== 20014
connect=0.061033 total=0.081832 code=200
=== 20011
curl: (56) Recv failure: Connection reset by peer
connect=0.040519 total=0.061266 code=000
=== 20016
curl: (28) Operation timed out after 8002 milliseconds with 0 bytes received
connect=0.040536 total=8.002997 code=000
=== 20018
curl: (28) Failed to connect to srv.cs-202-20.lab port 20018 after 5002 ms: Timeout was reached
connect=0.000000 total=5.002679 code=000
=== 20012
curl: (7) Failed to connect to srv.cs-202-20.lab port 20012 after 40 ms: Couldn't connect to server
connect=0.000000 total=0.040686 code=000
[1]+  Exit 124                timeout 40 tcpdump -ni eth0 -w t3.pcap 'host 10.53.0.80 and (tcp or icmp)' 2> /dev/null
```

Вивід кроку 3.2:

```
root@cs-202-20:/lab/work# P="20014 20011 20016 20018 20012"
for p in $P; do
  echo "=== $p"
  tcpdump -r t3.pcap -nn -S -ttt "tcp port $p or (icmp and icmp[30:2] = $p)" 2>/dev/null \
    | sed -E 's/, options \[[^]]*\]//'
done
=== 20014
 00:00:00.000000 IP 10.53.1.1.39948 > 10.53.0.80.20014: Flags [S], seq 2597463329, win 64240, length 0
 00:00:00.000078 IP 10.53.0.80.20014 > 10.53.1.1.39948: Flags [S.], seq 3394018336, ack 2597463330, win 65160, length 0
 00:00:00.020030 IP 10.53.1.1.39948 > 10.53.0.80.20014: Flags [.], ack 3394018337, win 502, length 0
 00:00:00.000053 IP 10.53.1.1.39948 > 10.53.0.80.20014: Flags [P.], seq 2597463330:2597463493, ack 3394018337, win 502, length 163
 00:00:00.000021 IP 10.53.0.80.20014 > 10.53.1.1.39948: Flags [.], ack 2597463493, win 508, length 0
 00:00:00.000601 IP 10.53.0.80.20014 > 10.53.1.1.39948: Flags [P.], seq 3394018337:3394018405, ack 2597463493, win 508, length 68
 00:00:00.000096 IP 10.53.0.80.20014 > 10.53.1.1.39948: Flags [F.], seq 3394018405, ack 2597463493, win 508, length 0
 00:00:00.019929 IP 10.53.1.1.39948 > 10.53.0.80.20014: Flags [.], ack 3394018405, win 502, length 0
 00:00:00.000114 IP 10.53.1.1.39948 > 10.53.0.80.20014: Flags [F.], seq 2597463493, ack 3394018406, win 502, length 0
 00:00:00.000018 IP 10.53.0.80.20014 > 10.53.1.1.39948: Flags [.], ack 2597463494, win 508, length 0
=== 20011
 00:00:00.000000 IP 10.53.1.1.49106 > 10.53.0.80.20011: Flags [S], seq 3345882993, win 64240, length 0
 00:00:00.000039 IP 10.53.0.80.20011 > 10.53.1.1.49106: Flags [S.], seq 1085218695, ack 3345882994, win 65160, length 0
 00:00:00.020089 IP 10.53.1.1.49106 > 10.53.0.80.20011: Flags [.], ack 1085218696, win 502, length 0
 00:00:00.000006 IP 10.53.1.1.49106 > 10.53.0.80.20011: Flags [P.], seq 3345882994:3345883157, ack 1085218696, win 502, length 163
 00:00:00.000081 IP 10.53.0.80.20011 > 10.53.1.1.49106: Flags [.], ack 3345883157, win 508, length 0
 00:00:00.000533 IP 10.53.0.80.20011 > 10.53.1.1.49106: Flags [R.], seq 1085218696, ack 3345883157, win 508, length 0
=== 20016
 00:00:00.000000 IP 10.53.1.1.58886 > 10.53.0.80.20016: Flags [S], seq 3882470136, win 64240, length 0
 00:00:00.000042 IP 10.53.0.80.20016 > 10.53.1.1.58886: Flags [S.], seq 2271065742, ack 3882470137, win 65160, length 0
 00:00:00.020021 IP 10.53.1.1.58886 > 10.53.0.80.20016: Flags [.], ack 2271065743, win 502, length 0
 00:00:00.000039 IP 10.53.1.1.58886 > 10.53.0.80.20016: Flags [P.], seq 3882470137:3882470300, ack 2271065743, win 502, length 163
 00:00:00.000012 IP 10.53.0.80.20016 > 10.53.1.1.58886: Flags [.], ack 3882470300, win 508, length 0
 00:00:07.962442 IP 10.53.1.1.58886 > 10.53.0.80.20016: Flags [F.], seq 3882470300, ack 2271065743, win 502, length 0
 00:00:00.040914 IP 10.53.0.80.20016 > 10.53.1.1.58886: Flags [.], ack 3882470301, win 508, length 0
=== 20018
 00:00:00.000000 IP 10.53.1.1.50054 > 10.53.0.80.20018: Flags [S], seq 719491444, win 64240, length 0
 00:00:01.042140 IP 10.53.1.1.50054 > 10.53.0.80.20018: Flags [S], seq 719491444, win 64240, length 0
 00:00:01.024245 IP 10.53.1.1.50054 > 10.53.0.80.20018: Flags [S], seq 719491444, win 64240, length 0
 00:00:01.023738 IP 10.53.1.1.50054 > 10.53.0.80.20018: Flags [S], seq 719491444, win 64240, length 0
 00:00:01.024083 IP 10.53.1.1.50054 > 10.53.0.80.20018: Flags [S], seq 719491444, win 64240, length 0
=== 20012
 00:00:00.000000 IP 10.53.1.1.57676 > 10.53.0.80.20012: Flags [S], seq 3823243216, win 64240, length 0
 00:00:00.000037 IP 10.53.0.80.20012 > 10.53.1.1.57676: Flags [R.], seq 0, ack 3823243217, win 0, length 0
```

| Порт | Помилка `curl` | `connect`, мс | `total`, мс | Що видно в дампі | Спосіб поведінки | Що перевіряти власнику сервісу |
|---|---|---|---|---|---|---|
| 20014 | Немає | 61,033 | 81,832 |	SYN, SYN-ACK, ACK; запит 163 байти, ACK; відповідь 68 байтів; FIN від сервера, FIN від клієнта, ACK | Нормальна відповідь, сервер закриває першим | Вміст відповіді |
| 20011 | (56) Recv failure: Connection reset by peer | 40,519 | 61,266 | 	З'єднання встановлено, запит підтверджено, приблизно через 0,5 мс RST-ACK від сервер | Скидання з'єднання після отримання запиту | Журнал застосунку |
| 20016 | (28) Operation timed out after 8002 milliseconds with 0 bytes received | 40,536 | 8002,997 | З'єднання встановлено, запит підтверджено, даних від сервера немає; приблизно через 8 с FIN від клієнта, ACK від сервера | Приймає запит і не відповідає | Потоки, черга запитів, залежності (БД, зовнішні сервіси), журнали |
| 20018 | (28) Failed to connect … after 5002 ms: Timeout was reached | 0 | 5002,679 | 5 сегментів SYN без жодної відповіді | Пакети відкидаються мовчки | Правила брандмауера, групи безпеки, маршрутизацію, чи доступний вузол |
| 20012 | (7) Failed to connect … after 40 ms: Couldn't connect to server | 0 | 40,686 | SYN, одразу RST-ACK від сервера (seq 0, win 0) | Негайна відмова у з'єднанні | Чи запущений сервіс і чи слухає цей порт та адресу |

1. Для кожного порту з помилкою `Couldn't connect to server` визначте за дампом, хто відхилив з'єднання і яким способом. Якщо такий порт у вашому варіанті один, опишіть, як у дампі виглядав би другий спосіб відхилення.

2. Два порти дають помилку `curl` з кодом 28. Чим вони відрізняються за значенням `connect` і за дампом? Що це означає для пошуку причини?

3. Для порту, на якому сервер не відповідає: чи отримав вузол `srv` тіло `order=42`? Наведіть рядок дампу. Чи можна з цього зробити висновок, що замовлення оброблено?

4. Для порту, на якому з'єднання скасовано: на якому етапі надійшов сегмент RST? Що клієнт може сказати про виконання запиту?

5. Скільки сегментів SYN надіслано на порт, пакети на який відкидаються, і з якими інтервалами? Чому інтервали саме такі в цій версії ядра?

## Завдання 4. Потік байтів і дейтаграми

Вивід кроків 4.1 і 4.2:

```
root@cs-202-20:/lab/work# cd /lab/work
timeout 4 tcpdump -ni eth0 -S 'host 10.53.0.80 and tcp port 9000 and tcp[tcpflags] & tcp-push != 0' > t4.txt 2>/dev/null &
sleep 1; msg-client tcp; wait
sed -E 's/, options \[[^]]*\]//' t4.txt
[1] 68
connected from port 50918; waiting 0.5 s before reading
recv #1: 36 bytes: 1:ECHO;2:ALFA;3:TANGO;4:KILO;5:GOLF;
connection closed by server; recv() calls with data: 1
[1]+  Exit 124                timeout 4 tcpdump -ni eth0 -S 'host 10.53.0.80 and tcp port 9000 and tcp[tcpflags] & tcp-push != 0' > t4.txt 2> /dev/null
23:10:34.044884 IP 10.53.0.80.9000 > 10.53.1.1.50918: Flags [P.], seq 520834713:520834720, ack 494045927, win 510, length 7
23:10:34.065138 IP 10.53.0.80.9000 > 10.53.1.1.50918: Flags [P.], seq 520834720:520834727, ack 494045927, win 510, length 7
23:10:34.085333 IP 10.53.0.80.9000 > 10.53.1.1.50918: Flags [P.], seq 520834727:520834735, ack 494045927, win 510, length 8
23:10:34.105537 IP 10.53.0.80.9000 > 10.53.1.1.50918: Flags [P.], seq 520834735:520834742, ack 494045927, win 510, length 7
23:10:34.125724 IP 10.53.0.80.9000 > 10.53.1.1.50918: Flags [P.], seq 520834742:520834749, ack 494045927, win 510, length 7

root@cs-202-20:/lab/work# timeout 4 tcpdump -ni eth0 'host 10.53.0.80 and udp port 9000' > t4u.txt 2>/dev/null &
sleep 1; msg-client udp; wait
cat t4u.txt
[1] 73
sent 1 datagram from port 43880; waiting 0.5 s before reading
recvfrom #1: 7 bytes: 1:ECHO;
recvfrom #2: 7 bytes: 2:ALFA;
recvfrom #3: 8 bytes: 3:TANGO;
recvfrom #4: 7 bytes: 4:KILO;
recvfrom #5: 7 bytes: 5:GOLF;
no more datagrams for 2 s; recvfrom() calls with data: 5
[1]+  Exit 124                timeout 4 tcpdump -ni eth0 'host 10.53.0.80 and udp port 9000' > t4u.txt 2> /dev/null
23:10:43.876499 IP 10.53.1.1.43880 > 10.53.0.80.9000: UDP, length 5
23:10:43.876750 IP 10.53.0.80.9000 > 10.53.1.1.43880: UDP, length 7
23:10:43.876770 IP 10.53.0.80.9000 > 10.53.1.1.43880: UDP, length 7
23:10:43.876780 IP 10.53.0.80.9000 > 10.53.1.1.43880: UDP, length 8
23:10:43.876789 IP 10.53.0.80.9000 > 10.53.1.1.43880: UDP, length 7
23:10:43.876798 IP 10.53.0.80.9000 > 10.53.1.1.43880: UDP, length 7
```

Вивід кроків 4.3 і 4.4:

```
root@cs-202-20:/lab/work# timeout 5 tcpdump -ni eth0 '(dst host 10.53.0.53 and dst port 53) or (src host 10.53.0.53 and src port 53)' > t4d.txt 2>/dev/null &
sleep 1; dig +short $SRV; dig +short +tcp $SRV; wait
echo "TCP: $(grep -c Flags t4d.txt)  UDP: $(grep -v Flags t4d.txt | grep -c IP)"
[1] 78
10.53.0.80
10.53.0.80
[1]+  Exit 124                timeout 5 tcpdump -ni eth0 '(dst host 10.53.0.53 and dst port 53) or (src host 10.53.0.53 and src port 53)' > t4d.txt 2> /dev/null
TCP: 10  UDP: 2
root@cs-202-20:/lab/work# timeout 8 tcpdump -ni eth0 -ttt 'host 10.53.0.80 and (udp portrange 5398-5399 or icmp)' > t4i.txt 2>/dev/null &
sleep 1
dig @10.53.0.80 -p 5399 +tries=3 +time=1 $SRV | grep -E '^;; (comm|no )'
dig @10.53.0.80 -p 5398 +tries=3 +time=1 $SRV | grep -E '^;; (comm|no )'
wait; cat t4i.txt
[1] 91
;; communications error to 10.53.0.80#5399: connection refused
;; communications error to 10.53.0.80#5399: connection refused
;; communications error to 10.53.0.80#5399: connection refused
;; no servers could be reached
;; communications error to 10.53.0.80#5398: timed out
;; communications error to 10.53.0.80#5398: timed out
;; communications error to 10.53.0.80#5398: timed out
;; no servers could be reached
[1]+  Exit 124                timeout 8 tcpdump -ni eth0 -ttt 'host 10.53.0.80 and (udp portrange 5398-5399 or icmp)' > t4i.txt 2> /dev/null
 00:00:00.000000 IP 10.53.1.1.52334 > 10.53.0.80.5399: UDP, length 58
 00:00:00.000050 IP 10.53.0.80 > 10.53.1.1: ICMP 10.53.0.80 udp port 5399 unreachable, length 94
 00:00:00.020124 IP 10.53.1.1.39612 > 10.53.0.80.5399: UDP, length 58
 00:00:00.000029 IP 10.53.0.80 > 10.53.1.1: ICMP 10.53.0.80 udp port 5399 unreachable, length 94
 00:00:00.020071 IP 10.53.1.1.45064 > 10.53.0.80.5399: UDP, length 58
 00:00:00.000059 IP 10.53.0.80 > 10.53.1.1: ICMP 10.53.0.80 udp port 5399 unreachable, length 94
 00:00:00.029226 IP 10.53.1.1.46044 > 10.53.0.80.5398: UDP, length 58
 00:00:01.000307 IP 10.53.1.1.59024 > 10.53.0.80.5398: UDP, length 58
 00:00:01.000815 IP 10.53.1.1.35339 > 10.53.0.80.5398: UDP, length 58
```

| Показник | TCP | UDP |
|---|---|---|
| Кількість повідомлень, надісланих сервером | | |
| Кількість сегментів або дейтаграм з даними в дампі | | |
| Кількість викликів читання з даними на клієнті | | |
| Пакетів для одного запиту DNS (крок 4.3) | | |

| Порт UDP | Що відповів сервер (за дампом) | Повідомлення `dig` | Хто виконав повторні спроби |
|---|---|---|---|
| 5399 |  |  |  |
| 5398 |  |  |  |

1. Сервер надіслав повідомлення окремими сегментами, а клієнт отримав їх одним викликом. Де повідомлення об'єдналися? Як клієнт мав би розділити їх, якби межі не були позначені символом `;`?

2. Чому та сама послідовність дій через UDP дала окремий результат для кожного повідомлення?

3. Чому запит DNS через TCP потребує стільки пакетів? Скільки з них припадає на встановлення і закриття з'єднання?

4. Чому для порту 5399 `dig` повідомляє `connection refused`, хоча з'єднання UDP не існує? Чим цей механізм відрізняється від відмови TCP у завданні 3?

## Завдання 5. Вікно і RTT

**Прогноз** (записати до вимірювання). RTT із завдання 1: 20,207 мс. Найбільша швидкість для вікна 131072 байти: 51,88 Мбіт/с.

Вивід кроків 5.2 і 5.3:

```
root@cs-202-20:/lab/work# cd /lab/work                                                                                                   
iperf3 -c $SRV -p $IPERF_PORT -C cubic -t 8 -w 131072 > t5w.txt 2>&1 &
sleep 4; tcp-info $IPERF_PORT; wait
tail -4 t5w.txt
[1] 103
10.53.1.1:57612 -> 10.53.0.80:5201 cubic  rtt:20.067/0.028 cwnd:288 bytes_acked:31916498 rwnd_limited:3559ms(92.2%) sndbuf_limited:180ms(4.7%) snd_wnd:194804
10.53.1.1:57598 -> 10.53.0.80:5201 cubic  rtt:20.088/5.68 cwnd:10 bytes_acked:202 snd_wnd:65024
[1]+  Done                    iperf3 -c $SRV -p $IPERF_PORT -C cubic -t 8 -w 131072 > t5w.txt 2>&1
[  5]   0.00-8.00   sec  63.4 MBytes  66.4 Mbits/sec    0             sender
[  5]   0.00-8.02   sec  63.4 MBytes  66.3 Mbits/sec                  receiver

iperf Done.
root@cs-202-20:/lab/work# cd /lab/work
iperf3 -c $SRV -p $IPERF_PORT -C cubic -t 8 -w 262144 > t5w.txt 2>&1 &
sleep 4; tcp-info $IPERF_PORT; wait
tail -4 t5w.txt
[1] 120
10.53.1.1:37398 -> 10.53.0.80:5201 cubic  rtt:20.078/5.688 cwnd:10 bytes_acked:202 snd_wnd:65024
10.53.1.1:37414 -> 10.53.0.80:5201 cubic  rtt:20.086/0.043 cwnd:622 bytes_acked:62027126 rwnd_limited:3348ms(86.7%) sndbuf_limited:375ms(9.7%) snd_wnd:222192
[1]+  Done                    iperf3 -c $SRV -p $IPERF_PORT -C cubic -t 8 -w 262144 > t5w.txt 2>&1
[  5]   0.00-8.00   sec   125 MBytes   131 Mbits/sec    0             sender
[  5]   0.00-8.02   sec   125 MBytes   131 Mbits/sec                  receiver

iperf Done.
```

<!-- snd_wnd і rtt брати з рядка з'єднання з даними. -->

| Вимірювання | Ключ `-w` | `snd_wnd`, байт | `rtt`, мс | `snd_wnd × 8 / rtt`, Мбіт/с | Виміряно `iperf3`, Мбіт/с | `rwnd_limited` |
|---|---|---|---|---|---|---|
| 5.2 | | | | | | |
| 5.3 | 2 × `<W>` | | | | | |
| 5.3 | без ключа | | | | | |

1. Чому `snd_wnd` не дорівнює значенню ключа `-w`? Чому для розрахунку слід брати саме `snd_wnd`?

2. Що означає поле `rwnd_limited` і чому його значення різко менше без ключа `-w`?

3. У вимірюванні без ключа `-w` значення `rtt` більше, ніж у завданні 1. Звідки взялася додаткова затримка?

4. Розрахуйте мінімальне вікно для швидкості 1 Гбіт/с за вашого RTT. Яке вікно знадобилося б для тієї самої швидкості за RTT 150 мс?

## Завдання 6. Втрати і перевантаження

Вивід кроку 6.1:

```
root@cs-202-20:/lab/work# cd /lab/work
tc -s qdisc show dev eth0 | grep -E 'Sent|dropped'
iperf3 -c $SRV -p 5201 -C cubic -t 10 > t6a.txt 2>&1
tc -s qdisc show dev eth0 | grep -E 'Sent|dropped'
cat t6a.txt
 Sent 2177409449 bytes 1442388 pkt (dropped 0, overlimits 0 requeues 0) 
 Sent 4155833427 bytes 2749502 pkt (dropped 0, overlimits 0 requeues 0) 
Connecting to host srv.cs-202-20.lab, port 5201
[  5] local 10.53.1.1 port 41820 connected to 10.53.0.80 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   152 MBytes  1.27 Gbits/sec    0   8.71 MBytes       
[  5]   1.00-2.00   sec   181 MBytes  1.52 Gbits/sec    0   8.71 MBytes       
[  5]   2.00-3.00   sec   183 MBytes  1.53 Gbits/sec    0   8.71 MBytes       
[  5]   3.00-4.00   sec   186 MBytes  1.56 Gbits/sec    0   8.71 MBytes       
[  5]   4.00-5.00   sec   185 MBytes  1.55 Gbits/sec    0   8.71 MBytes       
[  5]   5.00-6.00   sec   187 MBytes  1.57 Gbits/sec    0   8.71 MBytes       
[  5]   6.00-7.00   sec   188 MBytes  1.58 Gbits/sec    0   8.71 MBytes       
[  5]   7.00-8.00   sec   188 MBytes  1.58 Gbits/sec    0   8.71 MBytes       
[  5]   8.00-9.00   sec   174 MBytes  1.46 Gbits/sec    0   8.71 MBytes       
[  5]   9.00-10.00  sec   180 MBytes  1.51 Gbits/sec    0   8.71 MBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  1.76 GBytes  1.51 Gbits/sec    0             sender
[  5]   0.00-10.02  sec  1.76 GBytes  1.51 Gbits/sec                  receiver

iperf Done.
```

Вивід кроку 6.2:

```
root@cs-202-20:/lab/work# lab-loss <L>
tc -s qdisc show dev eth0 | grep -E 'Sent|dropped'
iperf3 -c $SRV -p 5201 -C cubic -t 10 > t6b.txt 2>&1
tc -s qdisc show dev eth0 | grep -E 'Sent|dropped'
cat t6b.txt
lab-loss 0
bash: syntax error near unexpected token `newline'
 Sent 4155844426 bytes 2749653 pkt (dropped 0, overlimits 0 requeues 0) 
 Sent 6154825343 bytes 4070334 pkt (dropped 0, overlimits 0 requeues 0) 
Connecting to host srv.cs-202-20.lab, port 5201
[  5] local 10.53.1.1 port 50624 connected to 10.53.0.80 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   159 MBytes  1.34 Gbits/sec    0   8.02 MBytes       
[  5]   1.00-2.00   sec   184 MBytes  1.55 Gbits/sec    0   8.02 MBytes       
[  5]   2.00-3.00   sec   182 MBytes  1.53 Gbits/sec    0   8.02 MBytes       
[  5]   3.00-4.00   sec   183 MBytes  1.54 Gbits/sec    0   8.02 MBytes       
[  5]   4.00-5.00   sec   182 MBytes  1.53 Gbits/sec    0   8.02 MBytes       
[  5]   5.00-6.00   sec   187 MBytes  1.57 Gbits/sec    0   8.02 MBytes       
[  5]   6.00-7.00   sec   186 MBytes  1.56 Gbits/sec    0   8.02 MBytes       
[  5]   7.00-8.00   sec   189 MBytes  1.59 Gbits/sec    0   8.02 MBytes       
[  5]   8.00-9.00   sec   185 MBytes  1.55 Gbits/sec    0   8.02 MBytes       
[  5]   9.00-10.00  sec   182 MBytes  1.53 Gbits/sec    0   8.02 MBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  1.78 GBytes  1.53 Gbits/sec    0             sender
[  5]   0.00-10.02  sec  1.78 GBytes  1.53 Gbits/sec                  receiver

iperf Done.
qdisc netem 8001: root refcnt 3 limit 1000 
 Sent 6154825343 bytes 4070334 pkt (dropped 0, overlimits 0 requeues 0)
```

| Показник | 6.1 (без втрат) | 6.2 (втрати `<L>`) |
|---|---|---|
| Швидкість, Мбіт/с |  |  |
| `Retr` за весь час |  |  |
| Приріст `dropped` у `tc -s qdisc` |  |  |
| Найменше і найбільше `Cwnd` за секундами |  |  |

Розрахунок за формулою Матіса для вашого RTT і `<L>`:

1. У кроці 6.1 втрати не задавалися, проте `Retr` більше нуля. Що відкинуло ці сегменти? Підтвердіть рядком виводу `tc`.

2. Порівняйте `Retr` у кроці 6.2 з кількістю надісланих сегментів, помноженою на `<L>`. Кількість сегментів оцініть за обсягом переданих даних і MSS 1448 байтів.

3. Чим пояснюється розбіжність між виміряною швидкістю і оцінкою за формулою Матіса?

4. Як змінилася б швидкість у кроці 6.2, якби RTT був удвічі більшим? Відповідь обґрунтуйте формулою, а не вимірюванням.

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося:

## Декларація використання ШІ

Використовувалися інструменти ШІ: <!-- так / ні -->

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | | | |
