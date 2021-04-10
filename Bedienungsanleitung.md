# Download

Die aktuelle Gamcro Version kann [hier](https://github.com/CmdrVasquess/gamcro/releases) von Github heruntergeladen werden. Unter _Assets_ findet man u.A. zwei Dateien: `gamcro` und `gamcro.exe`. Das Erste ist die 64bit Linux Version, das Zweite ist die Windows Version. Z.Z. reicht es völlig aus, die Exe herunter zu laden.

# Installation

Keine! Ich möchte mich nicht mit Administratorrechten in Deinen Computer reinhängen. Und außerdem bin ich zu faul auch noch einen Installer zu bauen. Die Exe Datei kann irgendwo auf Deinem Rechner abgelegt und von dort gestartet werden. Unter Windows reicht ein Doppel-Klick und schon läufts. Es ist aber zu empfehlen, Gamcro in einen eigenen Ordner zu legen, weil es dort ein paar zusätzliche Dateien anlegt, die man dann alle schön beisammen hat. Das sieht dann etwa so aus:

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/gamcro-dir.png)

Die beiden Dateien `cert.pem` und `key.pem` werden für eine verschlüsselte Verbindung vom Web Browser zu Gamcro benötigt. Wenn beide fehlen, legt Gamcro die Dateien neu an. Der Browser wird dann feststellen, dass sich das Zertifikat der Gamcro Web UI geändert hat und warnen. Dazu später mehr.

Die Datei `auth.txt` wird nicht automatisch angelegt. Sie ist nicht einmal notwendig aber sie ist praktisch, wenn man den User und das Password für die Web GUI nicht jedes mal von Hand eingeben möchte, wenn Gamcro startet. Aber auch dazu später mehr.

# Starten

Gamcro ist ein Programm ohne grafische Benutzeroberfläche (GUI), es läuft also in einem Terminal(-fenster). Auf dem Rechner auf dem Gamcro läuft braucht man keine GUI, man Benutzt Gamcro ja über den Browser von einem anderen Rechner aus.

…TODO…