# Download

Die aktuelle Gamcro Version kann [hier](https://github.com/CmdrVasquess/gamcro/releases) von Github heruntergeladen werden. Unter _Assets_ findet man u.A. zwei Dateien: `gamcro` und `gamcro.exe`. Das Erste ist die 64bit Linux Version, das Zweite ist die Windows Version. Z.Z. reicht es völlig aus, die Exe herunter zu laden.

# Installation

Keine! Ich möchte mich nicht mit Administratorrechten in Deinen Computer reinhängen. Und außerdem bin ich zu faul auch noch einen Installer zu bauen. Die Exe Datei kann irgendwo auf Deinem Rechner abgelegt und von dort gestartet werden. Unter Windows reicht ein Doppel-Klick und schon läufts. Es ist aber zu empfehlen, Gamcro in einen eigenen Ordner zu legen, weil es dort ein paar zusätzliche Dateien anlegt, die man dann alle schön beisammen hat. Das sieht dann etwa so aus:

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/gamcro-dir.png)

Die beiden Dateien `cert.pem` und `key.pem` werden für eine verschlüsselte Verbindung vom Web Browser zu Gamcro benötigt. Wenn beide fehlen, legt Gamcro die Dateien neu an. Der Browser wird dann feststellen, dass sich das Zertifikat der Gamcro Web UI geändert hat und warnen. Dazu später mehr.

Die Datei `auth.txt` wird nicht automatisch angelegt. Sie ist nicht einmal notwendig aber sie ist praktisch, wenn man den User und das Password für die Web GUI nicht bei jedem Start von Gamcro von Hand eingeben möchte. Aber auch dazu später mehr.

# Starten

Gamcro ist ein Programm ohne grafische Benutzeroberfläche (GUI), es läuft also in einem Terminal(-fenster). Auf dem Rechner auf dem Gamcro läuft braucht man keine GUI, man Benutzt Gamcro ja über den Browser von einem anderen Rechner aus. Gestartet wird es wie gewohnt aus dem Teminal. Wenn die Dateien `cert.pem` und `key.pem` angelegt werden, dann landen die im aktuelle Arbeitsverzeichnis. Es empfiehlt sich also, vor dem Start mit `cd` in das Gamcro Verzeichnis, das Du wahrscheinlich angelegt hast, zu wechseln.

Unter Windows kann man Gamcro einfach durch einen Doppel-Klick starten. Dann wird Windows erst mal warnen, dass Du ein nicht 
signiertes Programm startest. Grundsätzlich ist das eine ernstzunehmende Warnung! Wenn Du `gamcro.exe` über den obigen Link von Github geladen und dabei darauf geachtet hast, dass sowohl Github als auch der Download sicher waren, also über **https://…** mit dem Bowerser Symbol für eine sichere Verbindung gelaufen ist, dann kannst Du sehr sicher sein, dass das Programm OK ist. (Es könnte natürlich immer noch sein, dass Github gehackt wurde…) Wenn Github nicht gehackt wurde, starte Gamcro trotz der Windows Warnung.

Nach dem Start taucht ein Terminal Fenster auf, dass folgendes Zeigt:

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/1st_start.png)

Gamcro benötigt einen Benutzer und ein Passwort, die abgefragt werden, wenn Du mit dem Browser auf die Web GUI zugreifen möchtest. Weil nichts weiter konfiguriert wurde fragt Gamcro, dass Du beides im Terminal Fenster eingibst, z.B. den Benutzer `MaxMustermann` mit dem Passwort `schlechtespasswort`. Das Password musst 2× blind eingegeben werden, ein wenig paranoid aber auch bewährt bei Terminal Anwendungen.

Beim ersten Start wird sich die Windows Firewall melden, weil Gamcro auf das Netzwerk zugreifen will. Ohne Netzwerk funktioniert Gamcro nicht sinnvoll. Deswegen muss man auch hier zustimmen. Dann aber sollte das Terminal Fenster ungefähr so aussehen:

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/upnrunning.png)

Damit läuft Gamcro erst mal. Die Sicherheitswarnung und die Firewall-Freischaltung sollten beim nächsten Start nicht mehr auftauchen. Benutzername und Password sind aber nirgends gespeichert und müssen beim nächsten Start wieder eingegeben werden. Wie man das ändern kann wird im nächsten Unterabschnitt beschrieben. Wer erst mal weiter ausprobieren will, kann beim Abschnitt _Die Web UI aufrufen_ weiter lesen.  

## Benutzername und Password dauerhaft festlegen

…TODO…

# Die Web GUI aufrufen

Gamcro hat eine Benutzeroberfläche die über jeden modernen Web Browser genutzt werden kann. Weil Gamcro auf einem Rechner in Deinem Netzwerk läuft, ist die Adresse, mit der man Gamcro im Browser aufruft etwas ungewöhnlich. Statt eines vergleichsweise leserlichen Namens, wie z.B. bei `https://github.com/`, besteht die Adresse aus Zahlen. Im Bild oben ist das `https://192.168.122.73:9420/` — nicht sehr schön. Aber wenn man die Web GUI einmal im Browser geöffnet hat, kann man sich ein Lesezeichen anlegen und darüber leicht wieder auf die Web GUI zugreifen.

Wer ein Tablet oder ein Smart Phone mit QR-Code Scanner benutzt, kann sich im Terminal einen QR-Code ausgeben lassen, der es einem noch einfacher macht, sich mit der Web GUI zu verbinden. Für die Anzeige des QR-Codes muss man beim Start das Flag `-qr` verwenden.

Beim Basic Auth login wird als Web Seite (Realm), bei der man sich anmeldet, nun ein zufälliger Code angezeigt, den man mit der Ausgabe im Terminal vergleichen kann. Damit kann man noch sicherer sein, dass man sich mit dem richtigen Gamcro Server verbindet.

![Gamcro Realm abgleichen](https://github.com/CmdrVasquess/gamcro/blob/main/doc/gamcro-realm.png)
