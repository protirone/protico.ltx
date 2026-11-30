<!--
% This file is part of the Open Source project 'proTirone'
% (c) 2025 Karsten Reincke (https://github.com/protirone/protico.ltx)
% It is distributed under the terms of the creative commons license
% CC-BY-4.0 (= https://creativecommons.org/licenses/by/4.0/)
-->
<!-- LTeX:Language=de-DE -->


### 1) IPv6-Adresse [→ ZP:Sheet:2]


* bestehen aus 128 Bits (= 16 Bytes)
* werden zur Verschriftlichung in 8 Blöcke zu je 2 Bytes aufgeteilt
* jedes Bytes hexadezimal notiert
* 2 benachbarte Bytes bilden ein Paar und werden vom folgenden durch einen \texttt{:} abgetrennt.
* Die Bytes werden mit abnehmender Wertigkeit von links nach rechts ausgegeben.
* Führende Nullen in einem Byte-Paar weglassbar. 
* Einmal in einer zusammenhängenden Gruppe von Null-Blöcken alle 0 weglassbar

Beispiel:

* 2001:0db8:0000:08d3:0000:8a2e:0070:7344 
* → 2001:db8:0:8d3:0:8a2e:70:7344
* → 2001:db8::8d3:0:8a2e:70:7344
* [ → [https://de.wikipedia.org/wiki/IPv6](https://de.wikipedia.org/wiki/IPv6) ]

Anmerkung:

* In IPv6-Adressen gibt es keine Netzmaske! Der Netzanteil wird ausschließlich in CIDR-Notation markiert 
* Verteilung:
  * IANA → RIR (Regional Internet Registry) (z.B. ripe.net): /32-Ipv6-Netz
  * RIR → ISP (Internetprovider): /48-IPv6-Netz
  * ISP → Kunde: /56-IPv6-Netz
  * Kunde → jedes Gerät : 64Bit-Identifier


---

<!-- uebung::start -->
<span style="color: green;">_ÜBUNG_</span> <span style="color:magenta;">LF09:11:IPv6:01</span>

Finden Sie mit `ipconfig` bzw.  `ifconfig` Ihre IPv6-Adresse im Schulnetz

* [ ] Finden Sie mit `ipconfig` bzw.  `ifconfig` bzw.`pwsh GetNetIPAddress` Ihre IPv6-Adresse im Schulnetz
* [ ] Geben Sie die IPv6-Netzadresse des Schulnetzes an.
  
<!-- uebung::end -->

---

<!-- uebung::start -->
<span style="color: green;">_ÜBUNG_</span> <span style="color:magenta;">LF09:11:IPv6:02</span>

* [ ] Verdichten Sie die IPv6-Adresse `2001:0db8:0000:08d3:0000:0000:8a2e:7344`
* [ ] Expandieren Sie die IPv6-Adresse `fc00::8a2e:0:0:70:7344`
  
<!-- uebung::end -->

Lösung:

* `2001:0db8:0000:08d3:0000:0000:8a2e:7344` => `2001:db8:0:08d3::8a2e:7344`
* `fc00::8a2e:0:0:70:7344` => `fc00:0000:0000:8a2e:0000:0000:0070:7344`

---


**[→ ZP:Sheet:3]**

* Zahlenmäßig stünden mit 16 Bytes `2^{128}` = `3,4 * 10^{38}` = `340 Sextillionen` IPv6-Adressen zur Verfügung
* Teil man die Zahl auf 8.000.000.000 Menschen auf ergibt sich:

`2^128 / 8.000.000.000 Menschen = ~3,4*10^38 / 8*10^9 = ~4,2 * 10^28 Adressen pro Mensch` 


Das ist immer noch unvorstellbar groß

### 2) IPv6-Adresstypen [→ ZP:Sheet:4]

* Adressklassen wie bei IPv4 gibt es in IPv6 nicht
* Adressentypen im Hinblick auf die Zwecke gibt es in IPv6 (fast) genaus, wie in IPv4 - nur heißen Sie anders:

* __Unspecified Address__ = 0:0:0:0:0:0:0:0/128 = ::/128
* __Global Unicast Address__ = 
  * weltweit gültig, 
  * ins Internet routbar
  * Erkennungspräfix: 2000::/3 ( 0x[20|00] = 00100000|00000000 )
* __Link Local Unicast-Address__ = 
  * nur innnerhalb einer Broadcastdomäne gültig, 
  * nicht routbar 
  * quasi MAC-Adresse
  * Erkennungspräfix: fe80::/10 ( 0x[fe|80] = 111111110|100000000)
  * Mit Algorithmus aus MAC-Adresse errechenbar = quasi eine APIPA-Adresse
* __Unique Local Address__ = 
  * ULA
  * nicht ins Internet routbar
  * in einem privaten Netz routbar
  * wie private IPv4-Adressen
  * Erkennungspräfix: fc00::/7 ( 0x[fc|00] = 11111100|000000000)
  * Subsegmentierung mittels L-Bit (= 8. Bit im ersten Byte):
    * `L = 0` :- `fc00::/8` :- "is currently not defined" = darf/sollte nicht genutzt werden
    * `L = 1` :- `fd00::/8` :- signalisiert, dass Adresse lokal generiert worden ist
* __Loopback__ = 
  * allows a host to talk to itself over IPv6
  * wie superprivate Adressen
  * Erkennungspräfix: ::1/128 (= es gibt nur eine)

* __Unicast Address__ =
  * One-To-One-Adresse
  * _Global Unicast Address_ u. Link Local Unicast-Address u. Unique Local Address
* __Multicast Address__ =
  * One-to-Many-Adresse
  * wie IPv4 Multicastadressen 224.0.0.0/4
  * Erkennungspräfix: ff00::/8
* __Anycast Address__ =
  * One-to-Nearest-Adresse
  * Erkennungspräfix: Wie Global Unicast Adressen. Unterschied konfigurativ.

Für weitere Einzelheiten vgl. [https://www.ripe.net/media/documents/ipv6_reference_card.pdf](https://www.ripe.net/media/documents/ipv6_reference_card.pdf)


**Darf man ULA's nach eigenem Gutdünken ausfüllen?**

* *Im Prinzip ja*, wenn man das Präfix `fd00::/8` verwendet.
  * `fc00::/8` nicht verwenden, signalisiert eine 'unter Aufsicht generierte private IP-Adresse'
  * Verfahren dafür bisher nicht festgelegt ist.

**Realiter NEIN:** Es gibt eine begründete Konvention zur Erzeugung von ULA's:

 | Prefix/L	| Global ID (random) | Subnet ID | Interface ID
---|---|---|---|---|
Width | 8 | 40 | 16 | 64 |
Value | `fd` | `xx:xxxx:xxxx` | `yyyy` | zzzz:zzzz:zzzz:zzzz |

* nach [https://en.wikipedia.org/wiki/Unique_local_address](https://en.wikipedia.org/wiki/Unique_local_address)

Doppeltes Problem bei ULA's:

1. Wie stellt man sicher, dass in einem lokalen Netz IPv6-Adressen nicht doppelt auftauchen?
2. Wie organisiert man ein lokales Netz mit IPv6-Adressen so, dass bei einem Merger wenig Arbeit anfällt?

Dazu gibt es Vorschläge mit Zufallszahlen zu arbeiten: [https://www.rfc-editor.org/rfc/rfc4193](https://www.rfc-editor.org/rfc/rfc4193)

**Also: Man muss sich an das Schema halten:**, weil 

1. können Router leichter die Subnetzadresse herausfiltern (fester Platz)
2. wird die Wahrscheinlichkeit einer doppelten Adresse minimiert
3. können sich Rechner selbst eine Adresse für ein Subnetz errechnen 

Hinweis: 

* RfC = Request for Comments wird im Internet/Informatik oft wie ein Standard genommen: 
* "RFCs are the core output of the IETF."
* [https://www.ietf.org/process/rfcs/](https://www.ietf.org/process/rfcs/)

**Denkfrage:**

Wenn doch jedes Interface eines Rechners leicht eine routbare IPv6-Adresse bekommen kann,
wozu braucht man dann *Unique Local Addresses*?

*Antwort*: Um *Unique Local Addresses* zu verwenden, braucht man keinen Provider zu involvieren, muss also für dessen Bereitstellungsleistung auch nichts bezahlen.




### 3) IPv6-Segmentierung [→ ZP:Sheet:5]


**Grundsatz**: 

* 128-Bit IPv6-Adresse wird in 2 64Bit-Blöcke aufgeteilt.
* Die ersten 64 Bit identifizieren das Netzwerk (bei IPv4: Netzadresse)
* Die zweiten 64 Bit identifizieren das Interface (bei IPv4: Hostanteil)
* eine Segmentierung der Interface-ID ist  nicht möglich.
* ein Subnetting findet nur im Netzteil statt.

**Verfahren:**

* IANA →   RIR (Regional Internet Registry): /32-Ipv6-Netz
* RIR →  ISP (Internetprovider): /48-IPv6-Netz
* ISP →   Kunde: /56-IPv6-Netz
* Kunde →   Gerät : 64Bit-Identifier

Also:

1. Kunde kann - wenn er ein /64-IPv6-Netz erhält - 2^64 Geräte in die BCD einbinden.
2. Kunde kann - wenn er ein /64-IPv6-Netz erhält - damit keine Subnetzstruktur bilden.
3. Kunde kann Subnetting nur betreiben, wenn er IPb6-Netz mit kleinerer CIDR-Notation erhält:

Kleinstes mögliches Subnetting: /63-Netz ermöglicht 2 /64-Netze.

Anmerkungen: [→ ZP:Sheet:6]



