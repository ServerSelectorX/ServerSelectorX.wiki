A few common errors are listed below. The important lines are highlighted with an arrow (`<----`).
```
[11:37:51 WARN]: [ServerSelectorX] Task #1511 for ServerSelectorX v3.2.4 generated an exception
java.lang.ArrayIndexOutOfBoundsException: 11
```
This means that you are probably using a slot that is outside of your menu. For example, this might happen when you put an item in slot 12 while your menu only has 1 row. Set `rows` to a higher number (max 6) at the top of your config
***
```
09.02 19:25:36 [Server] WARN [ServerSelectorX] Plugin ServerSelectorX v3.2.4 generated an exception while executing task 873
09.02 19:25:36 [Server] INFO java.lang.NullPointerException: null
09.02 19:25:36 [Server] INFO at xyz.derkades.derkutils.bukkit.ItemBuilder.name(ItemBuilder.java:66) ~[?:?] <----
09.02 19:25:36 [Server] INFO at xyz.derkades.serverselectorx.SelectorMenu$1.run(SelectorMenu.java:207) ~[?:?]
09.02 19:25:36 [Server] INFO at org.bukkit.craftbukkit.v1_12_R1.scheduler.CraftTask.run(CraftTask.java:71) ~[spigot1122.jar:git-Spigot-3d850ec-809c399]
```
This usually occurs when using the item "AIR". You cannot use the item "AIR" in the menu. To remove an item, remove the whole section of the item (starting with the slot number)

Premium: To remove an item only when the server is online or offline, use `item: NONE`
***
```
[12:16:56] [Craft Scheduler Thread - 3633/WARN]: [ServerSelectorX] Plugin ServerSelectorX v3.2.4 generated an exception while executing task 2690525
java.lang.IllegalArgumentException: No enum constant org.bukkit.Material.SOMETHING <----
    at java.lang.Enum.valueOf(Enum.java:238) ~[?:1.8.0_111]
    at org.bukkit.Material.valueOf(Material.java:1) ~[spigot.jar:git-Spigot-5695bca-53fccdf]
    at xyz.derkades.serverselectorx.SelectorMenu$1.run(SelectorMenu.java:200) ~[?:?]
    at org.bukkit.craftbukkit.v1_12_R1.scheduler.CraftTask.run(CraftTask.java:71) ~[spigot.jar:git-Spigot-5695bca-53fccdf]
    at org.bukkit.craftbukkit.v1_12_R1.scheduler.CraftAsyncTask.run(CraftAsyncTask.java:52) [spigot.jar:git-Spigot-5695bca
```
You are using an invalid item name. Please see the [items not working](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#items-not-working) section of the FAQ for more info.
***
 ```
05.06 11:34:57 [Server] WARN Plugin ServerSelectorX v3.2.4 generated an exception while executing task 211
05.06 11:34:57 [Server] INFO xyz.derkades.serverselectorx.utils.ServerPinger$PingException: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
05.06 11:34:57 [Server] INFO at xyz.derkades.serverselectorx.utils.ServerPinger$ExternalServer.<init>(ServerPinger.java:186) ~[?:?]
05.06 11:34:57 [Server] INFO at xyz.derkades.serverselectorx.PingServersBackground.run(PingServersBackground.java:31) ~[?:?]
05.06 11:34:57 [Server] INFO at org.bukkit.craftbukkit.v1_11_R1.scheduler.CraftTask.run(CraftTask.java:71) ~[Spigot-1.11-snapshot.jar:git-Spigot-16c940b-0805f60]
05.06 11:34:57 [Server] INFO at org.bukkit.craftbukkit.v1_11_R1.scheduler.CraftAsyncTask.run(CraftAsyncTask.java:52) [Spigot-1.11-snapshot.jar:git-Spigot-16c940b-0805f60]
05.06 11:34:57 [Server] INFO at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142) [?:1.8.0_05]
05.06 11:34:57 [Server] INFO at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617) [?:1.8.0_05]
05.06 11:34:57 [Server] INFO at java.lang.Thread.run(Thread.java:745) [?:1.8.0_05]
05.06 11:34:57 [Server] INFO Caused by: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
05.06 11:34:57 [Server] INFO at sun.security.ssl.Alerts.getSSLException(Alerts.java:192) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.SSLSocketImpl.fatal(SSLSocketImpl.java:1917) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.Handshaker.fatalSE(Handshaker.java:301) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.Handshaker.fatalSE(Handshaker.java:295) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.ClientHandshaker.serverCertificate(ClientHandshaker.java:1369) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.ClientHandshaker.processMessage(ClientHandshaker.java:156) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.Handshaker.processLoop(Handshaker.java:925) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.Handshaker.process_record(Handshaker.java:860) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.SSLSocketImpl.readRecord(SSLSocketImpl.java:1043) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.SSLSocketImpl.performInitialHandshake(SSLSocketImpl.java:1343) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.SSLSocketImpl.startHandshake(SSLSocketImpl.java:1371) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.security.ssl.SSLSocketImpl.startHandshake(SSLSocketImpl.java:1355) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.net.www.protocol.https.HttpsClient.afterConnect(HttpsClient.java:563) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.net.www.protocol.https.AbstractDelegateHttpsURLConnection.connect(AbstractDelegateHttpsURLConnection.java:185) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.net.www.protocol.http.HttpURLConnection.getInputStream0(HttpURLConnection.java:1511) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.net.www.protocol.http.HttpURLConnection.getInputStream(HttpURLConnection.java:1439) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at sun.net.www.protocol.https.HttpsURLConnectionImpl.getInputStream(HttpsURLConnectionImpl.java:254) ~[?:1.8.0_05]
05.06 11:34:57 [Server] INFO at xyz.derkades.serverselectorx.utils.ServerPinger$ExternalServer.<init>(ServerPinger.java:169) ~[?:?]
05.06 11:34:57 [Server] INFO ... 6 more
05.06 11:34:57 [Server] INFO Caused by: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```
You are using an old version of java. Update to the latest version of java 7 or 8. If you use shared hosting (control panel only) please forward this to your host.

It's because older versions of java don't accept let's encrypt certificates. Update to Java 7u111 or 8u101 (or newer)