# Download
Gamcro wird als 64-Bit Linux Version und als 64-Bit Windows Version bereitgestellt. Neben der ursprünglichen Terminal Version gibt es für beide Betriebssysteme nun auch eine GUI Version, deren Namen auf ‚w‘ endet. Folgende Gamcro Versionen stehen also zum Download bereit:

- `gamcro.exe` – Terminal Version für Windows
- `gamcro` – Terminal Version für Linux
- `gamcrow.exe` – GUI Version für Windows
- `gamcrow` – GUI Version für Linux

Die Terminal Version hat einen geringeren Speicherbedarf und stellt an das Betriebssystem weniger Ansprüche. Die GUI basiert auf dem Plattformunabhängigen GUI Toolkit „fyne“. Dadurch muss das Betriebssystem höhere – aber heute nicht ungewöhnliche – Voraussetzungen erfüllen. I.W. geht es um OpenGL. Ist das nicht gegeben, dann kann man immer noch auf die Terminal Version zurückgreifen. Beide stellen die gleiche Funktionalität zur Verfügung und werden letztendlich über einen Web Browser bedient, so dass die eigentliche Benutzung gleich ausfällt. Lediglich das Starten unterscheidet sich.

_Download: [Alle Releases](https://github.com/CmdrVasquess/gamcro/releases)_ 

## Download prüfen

### Prüfen der PGP Signaturen

Die Dateien sind von CmdrVasquess mit dem Schlüssel mit der Schlüsselkennung 78D6C49F signiert.

Windows hat kein vorinstalliertes Werkzeug zur Prüfung. MS selbst stellt das Werkzeug „[signtool](https://docs.microsoft.com/en-us/windows/win32/seccrypto/signtool)“ für das Terminal bereit.

Für Linux und Windows gibt es [GnuPG](https://gnupg.org/) mit dem PGP Signaturen geprüft werden können.

Im Terminal z.B.:
```
$ gpg --verify gamcrow.zip-v0.6.1.asc gamcrow.zip
```

### Prüfen der SHA-256 Prüfsumme

Unter Windows gibt es den Befehl „certutil.exe“, der im Terminal aufgerufen werden kann. Z.B.
`certutil -hashfile gamcrow.zip SHA256`. Der ausgegeben Hash kann dann mit der passende Zeile aus der Datei 
`gamcro-v0.6.1.sha256` verglichen werden.  

Unter Linux verwendet man einfach
```
sha256sum -c gamcro-v0.6.1.sha256
```
## Voraussetzungen für die GUI Version

_TODO (see [fyne Prerequsites](https://developer.fyne.io/started/#prerequisites) for now)_

# Installation

Gamcro wird als einzelnes Executable heruntergeladen und muss nicht installiert werden. Jedoch gibt es – je nach Betriebssystem – beim ersten Start einige Dinge zu beachten. Nach dem Download könnte man Gamcro sofort benutzen aber es ist zu empfehlen es in einem eigenen Ordner abzulegen, weil dort von Gamcro ein paar eigene Dateien angelegt werden. Wer beide Versionen, die Terminal und die GUI Version, hat, kann sie in den selben Ordner legen, um die gleiche Konfiguration zu verwenden.

# Erster Start

Beim ersten Start benötigt Gamcro einige Angaben, um den Rechner, auf dem Gamcro läuft, so gut wie möglich vor unberechtigtem Zugriff zu schützen.

_Hierzu noch ein Hinweis:_

_Nicht nur Gamcro, sonder jedes Programm, dass es möglich macht, dass Benutzereingaben, die sonst nur direkt am Rechner stattfinden, über das Netzwerk angenommen werden, können ein Sicherheitsrisiko darstellen. Wenn es jemandem gelingt, unberechtigt über das Netzwerk auf ein solches Programm zuzugreifen, kann er einigen Schaden anrichten._

Um eine missbräuchliche Nutzung zu verhindern zu können benötigt Gamcro folgendes:

- **Eine Passphrase:** Mit dieser Passphrase sorgt Gamcro dafür, dass die Verbindung vom Web Browser auf dem
  Zweit-Rechner zu Gamcro auf dem Gaming PC verschlüsselt wird und dass außer Gamcro kein anderes Programm
  auf dem Gaming PC diese Verschlüsselung überwindet.

- **Ein Web User mit Password:** Nur mit diesem User kann man sich mit dem Web Browser vom Zweit-Rechner bei Gamcro anmelden.

## Passphrase festlegen

_TODO_

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/1st_start.png)

## Web User / Password festlegen

_TODO_

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/upnrunning.png)

## Windows Meldungen beim ersten Start

### Nicht signierte Software

Gamcro ist nicht durch MS signiert. Daher wird Windows beim ersten Start vor einer unbekannten App warnen. Tatsächlich ist es wichtig Software, die aus dem Internet geladen wird vor der ersten Verwendung sorgfältig zu prüfen (vgl. Abschnitt „Download“). Wenn Du das gemacht hast, dann kannst Du hier auch „Trotzdem ausführen“ unter „weitere Informationen“ wählen. 

### Freischaltung der Firewall

_TODO_

# Weitere Starts

Nach dem ersten Start werden die Daten zum Web User und zur Verschlüsselung im gleichen Verzeichnis abgelegt, in dem auch das Gamcro Executabel liegt. Der Ordern sollte nun als etwas so aussehen:

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/gamcro-dir.png)

Wenn Gamcro nun gestartet wird muss die Passphrase eingegeben werden. Die anderen Schritte, die beim ersten Start durchgeführt wurden, sind nun nicht mehr notwendig.

Solange keine Probleme auftreten, kann der Rest des Abschnitts „Weitere Starts“ übersprungen werden. Wer wissen möchte, was es mit den Dateien auf sich hat, kann hier aber gerne weiter lesen.

- `auth.txt`: Hier wird der Web User und sein Password gespeichert. Um sicherzustellen, dass dass Password geheim bleibt, wird es nicht im Klartext gespeichert. Stattdessen wird es als sog. „Salted Hash“ in der Datei abgelegt. Wer also sein Passwort vergisst, wird es auch in dieser Datei nicht wieder finden können. In dem Fall ist es am einfachsten, die Datei ‚auth.txt‘ zu löschen und sie beim nächsten Start von Gamcro erneut anzulegen.

- `cert.pem`: Das ist ein self-signed X.509 Zertifikat, dass Gamcro selbst erzeugt hat. Es wird bei der Verschlüsselung der Verbindung zum Web Browser benötigt. Der Common Name (CN) wird von Gamcro auf „JV:Gamcro“ gesetzt. Da andere Programme aber auch leicht self-signed Zertifikate mit diesem CN ausstellen können, ist der CN nicht von großem Interesse. – Um sicherzustellen, dass sich der Browser wirklich mit Gamcro verbindet, wird ein anderes Verfahren genutzt (s.u.).
- `key.pem`: Das ist der private Schlüssel zum o.g. X.509 Zertifikat. Damit dieser Schlüssel nicht von anderen Programme verwendet werden kann, ist er mit der Passphrase verschlüsselt.

# Den Web Browser verbinden

Gamcro hat eine Benutzeroberfläche die über jeden modernen Web Browser genutzt werden kann. Weil Gamcro auf einem Rechner in Deinem Netzwerk läuft, ist die Adresse, mit der man Gamcro im Browser aufruft etwas ungewöhnlich. Statt eines vergleichsweise leserlichen Namens, wie z.B. bei `https://github.com/`, besteht die Adresse aus Zahlen. Im Bild oben ist das `https://192.168.122.73:9420/` — nicht sehr schön. Aber wenn man die Web GUI einmal im Browser geöffnet hat, kann man sich ein Lesezeichen anlegen und darüber leicht wieder auf die Web GUI zugreifen.

Wer ein Tablet oder ein Smart Phone mit QR-Code Scanner benutzt, kann sich im Terminal einen QR-Code ausgeben lassen, der es einem noch einfacher macht, sich mit der Web GUI zu verbinden. Für die Anzeige des QR-Codes muss man beim Start das Flag `-qr` verwenden.

Beim Basic Auth login wird als Web Seite (Realm), bei der man sich anmeldet, nun ein zufälliger Code angezeigt, den man mit der Ausgabe im Terminal vergleichen kann. Damit kann man noch sicherer sein, dass man sich mit dem richtigen Gamcro Server verbindet.

![Gamcro Realm abgleichen](https://github.com/CmdrVasquess/gamcro/blob/main/doc/gamcro-realm.png)

# Die Gamcro Web GUI
_TODO_

# Spezielle Setups
_TODO_

- Multi Client
- Non-Local Network
- Bring your own certificate
