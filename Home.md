# Technische Dokumentation zum Linux-Client 

Diese Pakete liegen im linuxmuster.net Repo, einzubinden mit 

    deb http://pkg.linuxmuster.net/ xenial/
    deb http://pkg.linuxmuster.net/ trusty/
    deb http://pkg.linuxmuster.net/ precise/

## Paketstruktur

Die Einbindung eines Linux-Clients in linuxmuster.net wird durch drei Pakete realisiert, die jeweils eigene Aufgaben erfüllen.

* linuxmuster-client-auth 
* linuxmuster-client-shares 
* linuxmuster-client-profile

Die Konfiguration spezifischer Pakete erfolgt wenn nötig im Verzeichnis ''/etc/linuxmuster-client/`<paketname>`/'', im Verzeichnis ''/etc/linuxmuster-client/'' befinden sich Konfgurationsdateien und Verzeichnisse, die von allen Paketen genutzt werden. Die Verzeichnisstruktur ''/etc/linuxmuster-client'' wird vom Paket ''linuxmuster-client-auth'' angelegt, da dieses eine notwendige Abhängigkeit für die weiteren Pakete darstellt.

Um weiteren Komponenten die Ausführung eigener Konfigurationsskripte zu ermöglichen, legt das  Paket ''linuxmuster-client-auth'' außerden die folgenden Verzeichnisse an:

*  /etc/linuxmuster-client/boot.d
*  /etc/linuxmuster-client/pre-mount.d
*  /etc/linuxmuster-client/post-mount.d
*  /etc/linuxmuster-client/pre-umount.d
*  /etc/linuxmuster-client/post-umount.d

Beim Booten, beim Anmelden und Abmelden werden jweils alls Skripte im jeweiligen Verzeichnis abgearbeitet, gesteuert wir dies durch das Mount-Skript im Paket ''linuxmuster-client-shares''. \\

## linuxmuster-client-auth

*  Paket-Repository: https://github.com/linuxmuster/linuxmuster-client-auth
*  Issue-Tracker: https://github.com/linuxmuster/linuxmuster-client-auth/issues
Dieses Paket ermöglicht die Anmeldung auf den Clients gegen den LDAP Server auf dem Schulserver. 
*  Bei der Anmeldung wird (mit pam_mkhome) ein Homeverzeichnis aus der Vorlage in ''/etc/skel'' erzeugt. Der Pfad des Homeverzeichnisses entspricht dem im LDAP hinterlegten Wert. 
*  Die Benutzer administrator und pgmadmin des LDAP erhalten über sudo administrative Rechte auf dem Client.
*  Die IP Adresse des LDAP Servers sowie die Basdn wird standardmäßig beim booten aus dem DNS des Netzes abgeleitet und in die Konfiguration gepatcht. Dieses Verhalten kann in der Konfigurationsdatei abgestellt werden. Zuständig hierfür ist der Upstart Job ''linuxmuster-client-auth''

[Details zum Paket linuxmuster-client-auth](https://github.com/linuxmuster/linuxmuster-client-auth/wiki)

## linuxmuster-client-shares


*  Paket-Repository: https://github.com/linuxmuster/linuxmuster-client-shares

*  Issue-Tracker: https://github.com/linuxmuster/linuxmuster-client-shares/issues




*  Mountet die SAMBA-shares vom Musterlösungsserver mit pam_mount

*  Das Home auf dem Server wird in Unterverzeichnis im lokales Benutzerhome (auf dem Client) gemountet

*  Das Tauschverzeichns des Server wird nach /home/share auf dem Client gemountet

[Details zum Paket linuxmuster-client-shares](linuxmuster-client-shares)

## linuxmuster-client-profile


*  Paket-Repository: https://github.com/linuxmuster/linuxmuster-client-profile

*  Issue-Tracker: https://github.com/linuxmuster/linuxmuster-client-profile/issues



*  Standardeinstellungen werden von "linuxadmin" übernommen (statt /etc/skel)

*  Benutzerspezifische Einstellungen für einzelne Programme können auf dem Server hinterlegt werden

[Details zum Paket linuxmuster-client-profile](linuxmuster-client-profile)

## linuxmuster-client-extras


*  Paket-Repository: https://github.com/linuxmuster/linuxmuster-client-extras

*  Issue-Tracker: https://github.com/linuxmuster/linuxmuster-client-extras/issues



*  Bringt zusätzliche Scripte mit, die beim Login eines users mit userrechten ablaufen

*  Per Konfiguration mit einem Link, können diese scripte aktiviert werden

*  Eigene Scripte können auch aktiviert werden

[Details zum Paket linuxmuster-client-extras](linuxmuster-client-extras)


## linuxmuster-client-sudoers


*  Paket-Repository: https://github.com/linuxmuster/linuxmuster-client-sudoers



*  Datei in ''/etc/sudoers.d'' usern sudo-Rechte zu geben.
[Details zum Paket linuxmuster-client-sudoers](entwicklung/linuxclient/sudoers)

## leoclient

Mittlerweile gibt es den komfortableren und flexibleren leoclient2, der verschiedene VMs managen kann (siehe unten).


*  Paket-Repository: https://github.com/linuxmuster/leoclient

*  Issue-Tracker: https://github.com/linuxmuster/leoclient/issues



*  Zusätzliche Programme, die einen virtuellen Windows XP Client mit VirtualBox ermöglichen

[Details zum Paket leoclient](leoclient)


## leoclient2


*  Paket-Repository: https://github.com/linuxmuster/leoclient2

*  Zusätzliche Programme, die virtuelle Maschinen (verschiedene Linux- oder/und Windows-Betriebssysteme) mit VirtualBox bereitstellen

[Details zum Paket leoclient2](leoclient2)


## linuxmuster-client-truecrypt


*  Paket-Repository: https://github.com/linuxmuster/linuxmuster-client-truecrypt

*  Issue-Tracker: https://github.com/linuxmuster/linuxmuster-client-truecrypt/issues



*  Lädt das offizielle Truecrypt herunter und installiert es.

*  Jeder User in der Gruppe plugdev kann wegen sudoers Eintrag TrueCrypt benutzen

[Details zum Paket linuxmuster-client-truecrypt](linuxmuster-client-truecrypt)

## linuxmuster-client-tor-browser-bundle


*  Paket-Repository: https://github.com/linuxmuster/linuxmuster-client-tor-browser-bundle

*  Issue-Tracker: https://github.com/linuxmuster/linuxmuster-client-tor-browser-bundle/issues


Dieses Paket macht es möglich TOR (The Onion Router) zur Anonymisierung zu benutzen.

[Details zum Paket linuxmuster-client-tor-browser-bundle](linuxmuster-client-tor-browser-bundle)



