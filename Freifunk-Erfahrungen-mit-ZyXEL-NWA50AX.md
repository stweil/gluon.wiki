
# Freifunk-Erfahrungen mit ZyXEL NWA50AX

Die Freifunk-Knoten [Ladenburg-INTAKT-001](https://map.ffrn.de/#!/de/map/b8eca3e0f050),
[Ladenburg-INTAKT-002](https://map.ffrn.de/#!/de/map/b8eca3e0f062) und
[Ladenburg-INTAKT-003](https://map.ffrn.de/#!/de/map/b8eca3e0f05f)
versorgen mehrere Unterkünfte mit WLAN.

Da am Standort kein DSL verfügbar ist, erfolgt die Anbindung ans
Internet über Mobilfunk (LTE) mit einer Speedbox 2 der Telekom.

Der Knoten Ladenburg-INTAKT-001 ist per Ethernetkabel am Router
der Telekom angeschlossen, die beiden anderen Knoten sind per Mesh
verbunden.

## Ausfälle und sonstige Ereignisse

### 2022-12-23 16:20 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar.
Der angezeigte Speicherverbrauch begann kurz zuvor von 50 MB anzusteigen.

### 2022-12-26 17:00 Manueller Reboot Ladenburg-INTAKT-001

Alle Knoten laufen wieder unauffällig.

### 2023-01-03 16:20 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar.
Das ändert sich gegen 23:20.
Der angezeigte Speicherverbrauch sprang von 51 MB auf 110 MB.

### 2023-01-04 17:00 Manueller Reboot Ladenburg-INTAKT-001

Alle Knoten laufen wieder unauffällig.

### 2023-01-06 14:00 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar.
Das ändert sich gegen 17:00.
Der angezeigte Speicherverbrauch sprang von 50 MB auf 113 MB.

### 2023-01-06 18:57 Manueller Reboot Ladenburg-INTAKT-001

Alle Knoten laufen wieder unauffällig.

### 2023-01-07 19:45 Ausfall Ladenburg-INTAKT-002

### 2023-01-09 14:25 Reboot Ladenburg-INTAKT-001

Ladenburg-INTAKT-002 bleibt offline.

### 2023-01-09 14:45 Reboot Ladenburg-INTAKT-002

Alle Knoten laufen wieder unauffällig.

### 2023-01-10 16:30 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar.

### 2023-01-12 14:00 Umzug Router und Ladenburg-INTAKT-001

Die Geräte werden in einen anderen Raum gebracht.

### 2023-01-13 11:45 Umzug Router und Ladenburg-INTAKT-001

Die Geräte werden näher am Fenster positioniert.

### 2023-01-13 12:15 Einschalten Router und Ladenburg-INTAKT-001

Die beiden anderen Knoten gehen nicht online.
Ab 13 Uhr steigt der angezeigte Speicherverbrauch stetig an.

### 2023-01-13 14:15 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar.

### 2023-01-13 17:13 Manueller Reboot Speedbox

Ladenburg-INTAKT-001 ist wieder per ssh erreichbar, aber nicht per WLAN.
Die Mesh-Verbindungen werden nicht aufgebaut.

### 2023-01-13 17:13 Manueller Reboot Ladenburg-INTAKT-001

Kurze Zeit später sind die beiden anderen Knoten wieder online.
Der angezeigte Speicherverbrauch sinkt von 132 MB auf 50 MB.

Es läuft jetzt ein crond, der vor dem Neustart nicht da war,
möglicherweise, weil ich zuvor `crontag -e` aufgerufen hatte:
 1992 root      1316 S    /usr/sbin/crond -f -c /etc/crontabs -l 5

### 2023-01-13 21:00 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar.

### 2023-01-14 14:52 Manueller Reboot Speedbox

Ladenburg-INTAKT-001 ist wieder per ssh erreichbar, aber nicht per WLAN.
Die Mesh-Verbindungen werden nicht aufgebaut.
Siehe [[Protokoll|ladenburg-intakt-001-202301141452]].

### 2023-01-14 14:56 radio1 manuell disabled Ladenburg-INTAKT-001

Siehe [[Protokoll|ladenburg-intakt-001-202301141456]].
Dieses Protokoll zeigt falsche Zeiten an, da die Zeitsynchronisation nicht erfolgte.
Gegen Ende des Protokolls wird gemeldet, dass der Hauptspeicher ausgeht:
```
Sat Jan 14 09:20:21 2023 daemon.err hostapd: Could not set interface client1 flags (UP): Out of memory
```

### 2023-01-14 14:57 Manueller Reboot Ladenburg-INTAKT-001

Siehe [[Protokoll|ladenburg-intakt-001-202301141501]].

Wie bereits am Vortag zeigte der Knoten eine falsche Uhrzeit, möglicherweise verursacht durch Ausfall beider Zeitserver ntp.ffrn.de.
Die Zeit wurde daher manuell korrigiert:

```
root@Ladenburg-INTAKT-001:~# date
Sat Jan 14 10:37:14 CET 2023
root@Ladenburg-INTAKT-001:~# ntpd -d4 -n -q -p ntp.ffrn.de -p de.pool.ntp.org
ntpd: 'ntp.ffrn.de' is 2a01:4f8:140:4093::2
ntpd: 'de.pool.ntp.org' is 81.169.204.195
ntpd: sending query to 81.169.204.195
ntpd: sending query to 2a01:4f8:140:4093::2
ntpd: reply from 81.169.204.195: offset:+20196.094154 delay:0.074595 status:0x24 strat:2 refid:0x5fcc11ed rootdelay:0.017044 reach:0x01
ntpd: sending query to 81.169.204.195
ntpd: reply from 81.169.204.195: offset:+20196.117003 delay:0.041126 status:0x24 strat:2 refid:0x5fcc11ed rootdelay:0.017044 reach:0x03
ntpd: setting time to 2023-01-14 16:14:31.857815 (offset +20196.117003s)
root@Ladenburg-INTAKT-001:~# date
Sat Jan 14 16:14:50 CET 2023
```

### 2023-01-14 17:00 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar. Das ändert sich gegen 18:40.

### 2023-01-14 19:00 Manueller Reboot Ladenburg-INTAKT-001

Alle Knoten laufen wieder unauffällig.

### 2023-01-15 11:14 Reboot Ladenburg-INTAKT-001

Der Neustart wurde versehentlich durch Versuche mit einem Watchdog-Skript ausgelöst.
Die Zeit auf dem Knoten war wieder ein paar Stunden zurück.
Um das dauerhaft zu korrigieren, habe ich zwei zusätzliche Zeitserver konfiguriert.
Später zusätzlich wie vorgeschlagen
[Konfiguration für fastd](https://forum.ffrn.de/t/ausfall-freifunk-knoten-mit-unklarer-ursache/3568/17)
erweitert, damit der Betrieb robuster gegen eventuelle DNS-Störungen der Speedbox 2 wird.

### 2023-01-15 21:52 Reboot Ladenburg-INTAKT-001

Der Neustart wurde versehentlich durch Versuche mit einem Watchdog-Skript ausgelöst.

### 2023-01-16 00:15 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar. Das ändert sich gegen 01:45.
Siehe [[Protokoll|ladenburg-intakt-001-202301160657]].

### 2023-01-16 06:58 Manueller Reboot Ladenburg-INTAKT-001

Alle Knoten laufen wieder unauffällig.
Siehe [[Protokoll|ladenburg-intakt-001-202301160706]].

### 2023-01-16 19:30 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar. Das ändert sich gegen 20:15.
Da er (mit Unterbrechung) wieder per ssh erreichbar ist, wird er nicht sofort wieder neu gestartet,
sondern er werden zuvor ein paar Test gemacht.
Ausgehende Verbindungen auf IPv4 funktionieren, DNS für IPv4 funktioniert zunächst nicht, später dann doch wieder.
Es werden mehrere (bis zu 8) Prozesse gesehen, die möglicherweise den Anstieg der Last und des Speicherverbrauchs erklären:

```
ubus call network.interface notify_proto { "action": 0, "link-up": false, "keep": false, "interface": "wan" }
```

### 2023-01-16 23:00 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar.
Erst am nächsten Tag wird er um 10 Uhr durch den zuvor aktivierten Skript neu gestartet und damit wieder verfügbar.

### 2023-01-16 14:40 Ausfall Ladenburg-INTAKT-001

Der Knoten ist nicht mehr per ssh erreichbar.

### 2023-01-18 20:50 Ladenburg-INTAKT-001

Der Knoten läuft jetzt schon seit 13 Stunden ohne Ausfall.
Zur Absicherung ist jetzt eine dauerhafte SSH-Verbindung per IPv4 (also nicht über das Freifunk-VPN) eingerichtet.
Das 5-GHz-WLAN wurde wieder aktiviert, um zusätzliche Bandbreite für Clients bereitzustellen.

### 2023-01-19 11:41 Ausfall Ladenburg-INTAKT-001

Um 11:43 startete der Knoten neu (Auslöser unbekannt) und war danach wieder online.

### 2023-01-19 14:11 Ausfall Ladenburg-INTAKT-001

Die SSH-Verbindung per IPv4 funktionierte noch.

DNS funktioniert nur, wenn bei `nslookup` explizit die Speedbox 2 verwendet wird.

Manueller Neustart von `fastd` nicht möglich, da der Prozess nicht terminiert.
Nur mit `kill -KILL` ließ er sich zwangsweise beenden.
Danach war ein Neustart möglich, aber es wurde keine Verbindung zu den Gateways aufgebaut.

Nach manuellem Neustart war der Knoten ab 15:38 wieder im normalen Betrieb, allerdings nur rund eine Minute.
Erst 16:04 wieder normaler Betrieb nach weiterem Neustart. Vorher war der Knoten nur sporadisch erreichbar.

### 2023-01-20 18:15 Ausfall Ladenburg-INTAKT-001

Über Reverse SSH ließ sich der Knoten neu starten.
Testweise Mesh per WLAN um 20:25 deaktiviert mit `iw dev mesh0 mesh leave` gestoppt.

### 2023-01-24 23:30 Ausfall der Verbindung zum Gateway

Der Ausfall dauerte bis 0:40.
Danach läuft der Betrieb anscheinend wieder normal, aber nur noch mit einem Mesh-Link.
Um 7:14 Mesh Knoten nach 4 d 12 h weitgehend ungestörtem Betrieb manuell neu gestartet.
Nach dem Neustart läuft auch wieder das Mesh mit den beiden weiteren per WLAN angebundenen Knoten.
Die Verbindung für reverse ssh musste manuell gestartet werden,
da der automatische Start über `/etc/rc.local` zwar `ssh` gestartet hatte,
aber die Verbindung darüber nicht funktionierte.

### 2023-01-25 19:45 Ausfall Ladenburg-INTAKT-001

Reverse SSH funktioniert, DNS nur über IPv4. Manueller Neustart um 22:30.

## Auffälligkeiten in den Protokollen der Knoten

### crond

Auf dem Knoten Ladenburg-INTAKT-001 läuft ein Prozess `crond` zusätzlich zu `micrond`, nicht aber auf den beiden anderen Knoten. Warum zwei Prozesse für zeitgesteuerte Aufgaben?

Lösung: `crond` läuft, wenn in `/etc/crontabs` Einträge vorhanden sind, selbst wenn diese leer sind.

### ntp

Ladenburg-INTAKT-001 konnte offenbar auch die Zeit auf dem Knoten nicht einstellen, so dass die Uhrzeit mehrere Stunden in der Vergangenheit war. Eine manuelle Aktualisierung gegen de.pool.ntp.org lief problemlos.

Lösung: zwei weitere Zeitserver konfiguriert, so dass die Zeitsynchronisation jetzt zuverlässiger funktioniert.

### bat0

```
[ 3819.871813] br-client: received packet on bat0 with own address as source address (addr:b8:ec:a3:e0:f0:50, vlan:0)
```

### busybox

Busybox-Absturz mit fehlerhaftem Nullpointer-Lesezugriff:
```
root@Ladenburg-INTAKT-001:/etc/config# dmesg
[83403.895297] do_page_fault(): sending SIGSEGV to dhcpv6.script for invalid read access from 0000000b
[83403.895320] epc = 0041b29f in busybox[400000+4f000]
[83403.895356] ra  = 00422463 in busybox[400000+4f000]
root@Ladenburg-INTAKT-001:/etc/config# date
Thu Jan 19 08:54:33 CET 2023
root@Ladenburg-INTAKT-001:/etc/config# uptime 
 08:54:40 up 1 day,  1:13,  load average: 0.33, 0.31, 0.33
```

## Diagnose-Skript

```
date
uptime
# batctl br
batctl n
batctl if
# brctl show
ip a
ip r
# ip link
ip -6 r
dmesg
logread
ps wwww
```

## Diagnoseverbindung

Eine (hoffentlich) dauerhafte SSH-Verbindung für Diagnosezwecke zwischen Freifunk-Knoten
und einem Diagnoserechner mit fester IPv4-Adresse lässt sich so einrichten:

```
# Paketquellen aktualisieren.
opkg update
# Installation von openssh.
opkg install openssh-client-utils
# SSH-Schlüssel erzeugen.
ssh-keygen -t ed25519
```

Die so erzeugte Datei .ssh/id_ed25519.pub muss auf dem Diagnoserechner als authorisierter Host eingetragen werden.
Danach SSH-Verbindung vom Knoten zum Diagnoserechner aufbauen:

```
ssh -4 -R 127.0.0.1:4711:127.0.0.1:22 user@diagnoserechner sleep 9999999
```

Diese Verbindung läuft nicht über das Freifunk-VPN, sondern direkt über IPv4.
Jetzt kann der Diagnoserechner den Knoten seinerseits per SSH über IPv4 (und damit unabhängig vom Freifunk-VPN) erreichen:

```
ssh -p 4711 root@localhost
```

## Links

* https://wiki.freifunk.net/Mein_Freifunk_funktioniert_nicht_mehr
* https://ffmuc.net/wiki/doku.php?id=knb:ssh#abfrage_von_konfigurationsdaten
