[DoH](https://fr.wikipedia.org/wiki/Doh) est un protocole permettant de résoudre un nom de domaine à travers **HTTPS**, sécurisant ainsi les informations entre le client et le serveur DNS.

Windows prend nativement en charge ce protocole dans son client DNS.

## Gérer les fournisseurs DoH

Pour consulter la liste des serveurs DNS supportant DoH, nous entrons la commande suivante :

```powershell
Get-DNSClientDohServerAddress
```

Par défaut, les serveurs suivants sont embarqués :

```console
ServerAddress        AllowFallbackToUdp AutoUpgrade DohTemplate
-------------        ------------------ ----------- -----------
149.112.112.112      False              False       https://dns.quad9.net/dns-query
9.9.9.9              False              False       https://dns.quad9.net/dns-query
8.8.8.8              False              False       https://dns.google/dns-query
8.8.4.4              False              False       https://dns.google/dns-query
1.1.1.1              False              False       https://cloudflare-dns.com/dns-query
1.0.0.1              False              False       https://cloudflare-dns.com/dns-query
2001:4860:4860::8844 False              False       https://dns.google/dns-query
2001:4860:4860::8888 False              False       https://dns.google/dns-query
2606:4700:4700::1001 False              False       https://cloudflare-dns.com/dns-query
2606:4700:4700::1111 False              False       https://cloudflare-dns.com/dns-query
2620:fe::fe          False              False       https://dns.quad9.net/dns-query
2620:fe::fe:9        False              False       https://dns.quad9.net/dns-query
```

Nous allons à présent ajouter un serveur à cette liste, par exemple le serveur DNS de l'[association 42l](https://42l.fr/Service-DoH) :

```powershell
Add-DnsClientDohServerAddress -ServerAddress 185.216.27.142 -DohTemplate https://doh.42l.fr/dns-query
```

Nous constatons avec ```Get-DNSClientDohServerAddress``` que le nouveau serveur a bien été ajouté :

```
185.216.27.142       False              False       https://doh.42l.fr/dns-query
```
> **NOTE** :
Si nous souhaitons supprimer ou modifier ultérieurement une entrée, nous pouvons faire respectivement appel aux commandes ```Remove-DnsClientDohServerAddress``` et ```Set-DnsClientDohServerAddress```.
:::

## Configurer le client DNS

Tout d'abord, nous devons choisir l'**interface réseau** sur laquelle nous souhaitons configurer la ou les adresses du serveur DNS.

Pour lister les interfaces présentes sur notre machine, nous exécutons la commande suivante :

```powershell
Get-NetAdapter
```

Dans notre cas, nous avons les interfaces ci-dessous :
```console
Name                      InterfaceDescription                    ifIndex Status       MacAddress             LinkSpeed
----                      --------------------                    ------- ------       ----------             ---------
Ethernet                  Killer E2600 Gigabit Ethernet Contro...      10 Up           A4-BB-6D-D2-32-12         1 Gbps
Wi-Fi                     Killer(R) Wi-Fi 6 AX1650i 160MHz Wir...       6 Disconnected 94-E7-0B-A1-AD-D8          0 bps
Connexion réseau Bluet... Bluetooth Device (Personal Area Netw...       4 Disconnected 94-E7-0B-A1-AD-DC         3 Mbps
```

Nous décidons que l'interface ```Ethernet```, à savoir la *connection filaire*, doit à présent utiliser le serveur DNS de l'[association La Contre-Voie](https://lacontrevoie.fr/services/doh/) :

```powershell
Set-DnsClientServerAddress -InterfaceIndex 10 -ServerAddresses ("185.216.27.142")
```

Vérifions que la configuration a bien été appliquée :

```powershell
Get-DnsClientServerAddress -InterfaceIndex 10
```

```console
InterfaceAlias               Interface Address ServerAddresses
                             Index     Family
--------------               --------- ------- ---------------
Ethernet                            10 IPv4    {185.216.27.142}
Ethernet                            10 IPv6    {}
```

## Forcer l'utilisation de Doh

Par défaut Doh n'est pas activé, pour s'y faire nous nous rendons dans les [paramètres windows](ms-settings:network) et suivons les étapes suivantes :

1. Choisir l'**interface réseau** à configurer (Ethernet, WiFi ...)
2. Dans le paramètre *Attribution du serveur DNS*, cliquer sur le bouton *Modifier*
3. Sur la ou les versions des protocoles IP activés, pour chaque DNS, cliquer sur le menu déroulant *DNS sur HTTPS* et choisir l'option *Activé (modèle automatique)*
4. Cliquer sur le bouton *Enregistrer* pour prendre en compte les modifications

## Vérifier que DoH est bien utilisé

Maintenant que notre installation est en place, il est temps de vérifier ce qu'il en est concrètement. Pour cela, nous allons faire appel à l'outils ```pktmon``` (Packet Monitor), afin d'analyser le traffic réseau de notre machine.

```powershell
pktmon filter remove # Décharger tous les filtres
```

```powershell
pktmon filter add -p 53 # Limiter la capture de paquets sur le port 53
```

```powershell
pktmon start --capture -m real-time # Démarrer une session de capture en temps réel
```

Nous remarquons qu'aucune requête DNS sur le port 53 n'a pu être capturée, preuve que notre client DNS utilise désormais le protocole DoH.

```console
Données collectées :
    Compteurs de paquets, capture de paquets

Type de capture :
    Tous les paquets

Composants analysés :
    Tous

Filtres de paquet :
     # Nom    Port
     - ---    ----
     1 <vide>   53
Traitement en cours...
```

A contrario, si notre client DNS n'avait subit aucune modification, nous aurions alors pu capturer des informations telles que :

```console
11:34:46.538270900 PktGroupId 562949953421324, PktNumber 1, Apparence 4, Direction Rx , Type Ethernet , Composant 80, Edge 1, Filtre 1, OriginalSize 113, LoggedSize 113
        F4-6B-EF-67-96-74 > A4-BB-6D-D2-32-12, ethertype IPv4 (0x0800), length 113: 1.1.1.1.53 > 192.168.0.11.50388: 59025 2/0/0 CNAME chat.cdn.whatsapp.net., A 157.240.21.53 (71)
11:34:46.552387900 PktGroupId 562949953421325, PktNumber 1, Apparence 1, Direction Tx , Type Ethernet , Composant 80, Edge 1, Filtre 1, OriginalSize 75, LoggedSize 75
        A4-BB-6D-D2-32-12 > F4-6B-EF-67-96-74, ethertype IPv4 (0x0800), length 75: 192.168.0.11.54992 > 1.1.1.1.53: 49437+ A? windows.msn.com. (33)
```