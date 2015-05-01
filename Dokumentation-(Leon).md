Stand: Commit 4f2123de9bc3ada15510f164d1235c3000cb480d - 01.05.2015
#Grundstruktur der App
##Allgemeines zu den Threads
Die App benutzt zur Zeit folgende Threads:
* Der __Haupt-Thread__ wird durch das System geöffnet
* Der __Netzwerk-Thread__ wird zu Beginn der App durch den Hauptthread geöffnet
* Der __Server-Socket-Thread__ wird vom Netzwerk-Thread gestartet
* Der __Package-Input-Thread__ wird vom Netzwerk-Thread gestartet

Der Server-Socket-Thread und der Package-Input-Thread werden gebraucht, da sowohl das Annehmen von Verbindungen beim Host als auch das Abfragen der ObjectInputStreams, die für das Senden von Paketen benutzt werden, die jeweiligen Threads blockieren.

Da InputStream-Leseoperationen nicht auf Thread.interrupt() reagieren, ist es nicht möglich die Threads einfach zu beenden (wird von einigen als Bug angesehen: [Java Bug Database](http://bugs.java.com/view_bug.do?bug_id=4514257)).
Stattdessen werden die Sockets bzw. die Streams, von denen gelesen wird durch den Network-Thread geschlossen. Dadurch werfen die Leseoperationen eine IOException und der Thread wird beendet.
![](http://gdurl.com/1a5S)

##Kommunikation zwischen den Threads
Ein großer Teil der aktuellen Struktur zielt nur darauf ab, eine möglichst abstrakte Verbindung und trotzdem genügend Fehlerbehandlung bereitzustellen. Auf der abstraktesten Ebene ist es möglich, BluetoothPackages an eine Adresse (oder als Broadcast) zu schicken.

BluetoothPackages sind serialisierbar und wandern durch die ObjectStreams, die auf die Socket-Stream abstrahiert sind.

Die Klasse InterThreadCom schickt Nachrichten an die einzelnen Threads. Soweit wie möglich werden Nachrichten verschickt, deren Inhalt nicht an die Instanzen in den jeweiligen Threads gebunden ist. Dazu wird entweder auf Javas Serializable oder Androids Parcelable gesetzt.
Im Folgenden ist die bisher implementierte Kommunikation zwischen den Threads gezeigt:
![](http://gdurl.com/j6x4)