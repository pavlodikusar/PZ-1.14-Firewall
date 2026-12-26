# Практичне заняття 1.14. Впровадження міжмережевих екранів

У лабораторії немає образу Cisco ASA, тому практично виконано налаштування зонального міжмережевого екрана (ZBFW) на маршрутизаторі Cisco IOL з правилами, заданими в завданні для ASA. Команди для ASA наведено в розділі 5 без перевірки.

## 1. Топологія

| Пристрій | Інтерфейс | Адреса | Зона |
|---|---|---|---|
| ZFW | e0/0 (до NAT3) | 10.0.137.235/24 (DHCP) | OUTSIDE |
| ZFW | e0/1 (до PC2) | 10.10.10.1/24 | INSIDE |
| PC2 | eth0 | 10.10.10.10/24, DNS 8.8.8.8 | INSIDE |

![Топологія](01-topology.jpg)

Рис. 1. Топологія мережі

## 2. Базове налаштування та PAT

```
interface Ethernet0/0
 ip address dhcp
 ip nat outside
interface Ethernet0/1
 ip address 10.10.10.1 255.255.255.0
 ip nat inside
ip name-server 192.168.21.95 8.8.8.8
access-list 1 permit 10.10.10.0 0.0.0.255
ip nat inside source list 1 interface Ethernet0/0 overload
```

![Налаштування](02-config.jpg)

Рис. 2. Інтерфейси, DNS, зони та PAT

## 3. Зональний екран

Правила:

- звичайний доступ в Інтернет тільки по HTTP, HTTPS, DNS;
- повний доступ (TCP, UDP, ICMP) до `delta.mil.gov.ua` та `gsg0.sq.mil.gov.ua`;
- `gczi.mil.gov.ua` TCP/2222;
- `172.65.251.136` TCP/9980–9981, UDP/7985–7986;
- `91.233.103.43` TCP/11100;
- усе інше блокується та записується в журнал.

```
ip access-list extended ACL-FULL
 permit ip 10.10.10.0 0.0.0.255 host 104.18.22.164
 permit ip 10.10.10.0 0.0.0.255 host 104.18.23.164
 permit ip 10.10.10.0 0.0.0.255 host 192.159.102.28
 permit ip 10.10.10.0 0.0.0.255 host 20.95.102.9
 permit ip 10.10.10.0 0.0.0.255 host 89.162.232.178
 permit ip 10.10.10.0 0.0.0.255 host 194.42.202.167
 permit ip 10.10.10.0 0.0.0.255 host 89.162.232.202
ip access-list extended ACL-SPECIAL
 permit tcp 10.10.10.0 0.0.0.255 host 192.159.102.35 eq 2222
 permit tcp 10.10.10.0 0.0.0.255 host 172.65.251.136 range 9980 9981
 permit udp 10.10.10.0 0.0.0.255 host 172.65.251.136 range 7985 7986
 permit tcp 10.10.10.0 0.0.0.255 host 91.233.103.43 eq 11100

class-map type inspect match-any CM-L4
 match protocol tcp
 match protocol udp
 match protocol icmp
class-map type inspect match-all CM-FULL
 match access-group name ACL-FULL
 match class-map CM-L4
class-map type inspect match-all CM-SPECIAL
 match access-group name ACL-SPECIAL
 match class-map CM-L4
class-map type inspect match-any CM-WEB
 match protocol http
 match protocol https
 match protocol dns

policy-map type inspect PM-IN-OUT
 class type inspect CM-FULL
  inspect
 class type inspect CM-SPECIAL
  inspect
 class type inspect CM-WEB
  inspect
 class class-default
  drop log

zone security INSIDE
zone security OUTSIDE
interface Ethernet0/1
 zone-member security INSIDE
interface Ethernet0/0
 zone-member security OUTSIDE
zone-pair security IN-OUT source INSIDE destination OUTSIDE
 service-policy type inspect PM-IN-OUT
```

Адреси доменів отримано з DNS під час налаштування. Якщо вони зміняться, списки доступу треба оновити.

![Політика](03-policy.jpg)

Рис. 3. Політика зональної пари IN-OUT

## 4. Перевірка

![Пінг і порт 80](04-client-web.jpg)

Рис. 4. Пінг 8.8.8.8 заблоковано, TCP/80 дозволено

![Порти](05-client-ports.jpg)

Рис. 5. TCP/443 дозволено; сервери на TCP/11100 та TCP/9980 не відповіли

![Порт 8080](06-client-8080.jpg)

Рис. 6. TCP/8080 заблоковано

![Дозволені адреси](07-client-allowed.jpg)

Рис. 7. Доступ до двох доменів та `gczi` по TCP/2222

![Лічильники](08-acl.jpg)

Рис. 8. Спрацювання списків доступу

![Журнал](09-log.jpg)

Рис. 9. Заблоковані пакети в журналі

| Перевірка | Результат |
|---|---|
| ICMP 8.8.8.8 | заблоковано |
| TCP/80, TCP/443 | з'єднання встановлено |
| TCP/8080 | заблоковано |
| `delta`, `gsg0` (ICMP) | відповідь є |
| `gczi` TCP/2222 | з'єднання встановлено |
| `172.65.251.136` TCP/9980, `91.233.103.43` TCP/11100 | екран пропустив, сервер не відповів |
| `172.65.251.136` UDP/7985 | пакет пропущено, відповідь не перевірялась |

Для TCP/9980 та TCP/11100 пропуск підтверджують лічильники списків доступу і відсутність записів про блокування.

## 5. Ті самі правила для Cisco ASA (не перевірено)

```
interface GigabitEthernet0/0
 nameif outside
 security-level 0
 ip address dhcp setroute
 no shutdown
interface GigabitEthernet0/1
 nameif inside
 security-level 100
 ip address 10.10.10.1 255.255.255.0
 no shutdown

dns domain-lookup outside
dns server-group DefaultDNS
 name-server 192.168.21.95
 name-server 8.8.8.8

object network INSIDE_NET
 subnet 10.10.10.0 255.255.255.0
 nat (inside,outside) dynamic interface
object network DELTA
 fqdn v4 delta.mil.gov.ua
object network GSG
 fqdn v4 gsg0.sq.mil.gov.ua
object network GCZI
 fqdn v4 gczi.mil.gov.ua

access-list INSIDE_OUT extended permit ip 10.10.10.0 255.255.255.0 object DELTA
access-list INSIDE_OUT extended permit ip 10.10.10.0 255.255.255.0 object GSG
access-list INSIDE_OUT extended permit tcp 10.10.10.0 255.255.255.0 object GCZI eq 2222
access-list INSIDE_OUT extended permit tcp 10.10.10.0 255.255.255.0 host 172.65.251.136 range 9980 9981
access-list INSIDE_OUT extended permit udp 10.10.10.0 255.255.255.0 host 172.65.251.136 range 7985 7986
access-list INSIDE_OUT extended permit tcp 10.10.10.0 255.255.255.0 host 91.233.103.43 eq 11100
access-list INSIDE_OUT extended permit tcp 10.10.10.0 255.255.255.0 any eq 80
access-list INSIDE_OUT extended permit tcp 10.10.10.0 255.255.255.0 any eq 443
access-list INSIDE_OUT extended permit udp 10.10.10.0 255.255.255.0 any eq 53
access-list INSIDE_OUT extended permit tcp 10.10.10.0 255.255.255.0 any eq 53
access-group INSIDE_OUT in interface inside
```

## Висновок

Зональний екран на Cisco IOL пропускає з внутрішньої мережі веб-трафік, DNS та вказані у завданні адреси, а інший трафік блокує й записує в журнал. Налаштування на Cisco ASA практично не виконано через відсутність образу.
