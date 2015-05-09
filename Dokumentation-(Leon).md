Stand: Commit 526fef77eaf61c0ea234876b6db350ae8a33b2d9- 09.05.2015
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

##Begründung für die Struktur

Die Struktur ist auf den ersten Blick komplizierter als sie sein müsste. Man könnte z.B für einen großen Teil die Methode runOnUiThread der Klasse Activity benutzen. Der Grund für diese Struktur liegt darin, dass somit (meistens) nicht die Objektinstanzen direkt im anderen Thread verwendet werden, sondern eine durch Serialisierung/Deserialisierung eigene Instanz entsteht. Die Objekte sind somit voneinander unabhängig und man muss sich keine Gedanken um die Thread-Sicherheit machen.
Der Berührpunkt der Threads, die InterThreadCom, enthält Methoden, die von verschiedenen Threads ausgeführt werden. Sie ist kein eigener Thread, wie man vielleicht meinen könnte.

#Das Paket

Das übertragene Paket ist ein serialisierbares Objekt. Es wurde absichtlich darauf verzichtet die wesentlich schnelleren Parcelables (die unter Android eingeführt worden sind) zu verwenden, da diese nicht von jedem Gerät gleich behandelt werden. Sie sind auf Prozess- und Threadkommunikation beschränkt.
Das Paket hat ein Feld, das definiert, welcher Thread es erhalten soll. Der PackageInputThread betraut die InterThreadCom mit dem "Routing" in den entsprechenden Thread

#Das UI

Das UI besteht bisher aus 5 Activities:

* die __CardGamesActivity__ ist die Hauptactivity und bietet die Möglichkeit zwischen Host und Client zu entscheiden.
* die __ConnectActivity__ zeigt eine Liste mit Geräten an, die bereits bekannt sind. Auf Wunsch werden weitere Geräte gesucht.
* die __GameHostActivity__ öffnet den ServerSocket (indirekt) und bietet an, das Gerät sichtbar zu machen.

Die anderen Activities sind für das eigentliche Spiel.

#Die Verbindungen

Da Pakete nur an verbundene Geräte geschickt werden können, könnte man eine Kommunikation unter Clients noch wie folgt implementieren:

```java
//in NetworkHandler.java
    private void sendRoutedPackage(BluetoothPackage pkg, String address, String host){
        BluetoothMultiLayerConnection connection = connections.get(address);
        if(connection != null){
            //Schicke Paket direkt, wenn direkte Verbindung besteht
            sendPackage(pkg,connection);
            return;
        }
        //Packe Paket in ein anderes, das an den Host zum Weiterschicken gesendet wird
        BluetoothPackage wrapper = new BluetoothPackage(BluetoothPackage.HANDLER_DESTINATION_NETWORK,BluetoothPackage.ACTION_ROUTING_PACKAGE);
        HashMap<String, Object> data = new HashMap<>();
        data.put("originalPackage", pkg);
        data.put("destinationAddress", address);
        wrapper.setAdditionalData(data);
        sendPackage(wrapper,host);
    }

    private void handleInputPackage(Message msg) {
        Bundle data = msg.getData();
        BluetoothPackage pkg = (BluetoothPackage) data.getSerializable("package");
        switch(pkg.getAction()){
            case BluetoothPackage.ACTION_ROUTING_PACKAGE:
                //Das Paket im Paket soll weitergeleitet werden
                HashMap<String, Object> additionalData = pkg.getAdditionalData();
                BluetoothPackage originalPkg = (BluetoothPackage) additionalData.get("originalPackage");
                String destinationAddress = (String) additionalData.get("destinationAddress");
                sendPackage(originalPkg, destinationAddress);
                break;
        }
    }
```

Damit wäre es Möglich ein Paket in einem anderen an den Host zu schicken, der es weiter an einen anderen Client schickt.

#Probleme

Es haben sich einige Probleme herausgestellt, die die bisherige Implementierung hat. Teilweise ist es nicht möglich die Implementierung für den vorgesehenen Zweck zu verwenden. Das liegt unter anderem daran:

1. Der BluetoothSocket, der nach dem Pairen zurückgegeben wird, wenn sich Geräte noch nicht kennen, wirft sofort eine IOException bei Leseoperationen. Gemäß Dokumentation dürfte sich der Socket nicht von Sockets bei gepairten Geräten unterscheiden.
2. Der BluetoothServerSocket hat ein Interface, das impliziert, dass man mehrere Geräte verbinden kann. Allerdings kann der Server nur eine Verbindung aufbauen, weil eine UUID wird zu einem Rfcomm-Port gemappt (was nirgendwo dokumentiert wurde) und auf einem Port kann nur eine Verbindung laufen, also sind mehrere Geräte gar nicht möglich
3. Selbst wenn man mehere UUIDs benutzt, müsste man die jeweilige UUID vor(!) dem Verbindungsversuch den Geräten mitteilen, was nicht geht weil keine Verbindung besteht. Das Hartkodieren löst dieses Problem nicht, da immer noch nicht klar ist, welche UUID in einem konkreten Verbindungsversuch verwendet werden soll.
4. Die Methode die Google dokumentiert, um Verbindungen aufzubauen (createRfcommSocketToServiceRecord) funktioniert auf einigen Geräten nicht richtig. Möglicherweise werden dadurch die Probleme in Punkt 1 verursacht. Es gibt eine andere undokumentierte Methode, an die man nur durch Reflection kommt, was keine gute Lösung zu sein scheint