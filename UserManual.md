# Download

Gamcro is provided as a 64-bit Linux version and as a 64-bit Windows version. In addition to the original terminal version, there is now also a GUI version for both operating systems whose name ends in 'w'. The following Gamcro versions are available for download:

- `gamcro.zip` – Windows terminal version
- `gamcro.gz` – Linux terminal version
- `gamcrow.zip` – Windows GUI version
- `gamcrow.gz` – Linux GUI version

The terminal version has a lower memory requirement and makes fewer demands on the operating system. The GUI is based on the platform-independent GUI toolkit "fyne". As a result, the operating system has to fulfil higher - but today not unusual - requirements. I.W. it is about OpenGL. If this is not the case, one can always fall back on the terminal version. Both provide the same functionality and are ultimately operated via a web browser, so that the actual use is the same. Only the start-up differs.

_Download: [All Releases](https://github.com/CmdrVasquess/gamcro/releases)_ 

## Verify Download

### Verifying PGP Signatures

The files are signed by CmdrVasquess with the key with identifier 78D6C49F.

Windows does not have a pre-installed tool for checking. MS itself provides the tool "[signtool](https://docs.microsoft.com/en-us/windows/win32/seccrypto/signtool)" for the terminal.

For Linux and Windows there is [GnuPG](https://gnupg.org/) with which PGP signatures can be checked.

E.g. type in the terminal:
```
$ gpg --verify gamcrow.zip-v0.6.1.asc gamcrow.zip
```

### Verify SHA-256 Sums

On Windows, there is the command "certutil.exe", which can be called in the terminal. E.G.
`certutil -hashfile gamcrow.zip SHA256`. The hash output can then be compared with the matching line from the file `gamcro-v0.6.1.sha256`.

On Linux simply use
```
sha256sum -c gamcro-v0.6.1.sha256
```

##  Prerequsites for GUI Versions

_TODO (see [fyne Prerequsites](https://developer.fyne.io/started/#prerequisites) for now)_

# Installation

Gamcro is downloaded as a single executable and does not need to be installed. However, depending on the operating system, there are a few things to consider when starting Gamcro for the first time. After downloading, you could use Gamcro immediately, but it is recommended to put it in a separate folder, because Gamcro creates some files of its own there. If you have both versions, the terminal and the GUI version, you can put them in the same folder to use the same configuration.

# 1st Start

When Gamcro is started for the first time, it requires some information in order to protect the computer on which Gamcro is running as well as possible against unauthorised access.

_A note on this:_

_Not only Gamcro, but any program that allows user input, which would otherwise only take place directly on the computer, to be accepted via the network can pose a security risk. If someone succeeds in gaining unauthorised access to such a program via the network, they can cause some damage._

In order to prevent misuse, Gamcro requires the following:

- **A passphrase:** With this passphrase, Gamcro ensures that the connection from the web browser on the second computer to Gamcro on the gaming PC is encrypted and that no other program on the gaming PC except Gamcro can overcome this encryption.

- **A web user with password:** Only this user can be used to log in to Gamcro from the web browser on the second computer.

## Set Passphrase

_TODO_

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/1st_start.png)

## Set Web User / Password

_TODO_

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/upnrunning.png)

## Windows messages at first start

### Unsigned Software

Gamcro is not signed by MS. Therefore, Windows will warn about an unknown app the first time it is started. In fact, it is important to carefully check software downloaded from the Internet before using it for the first time (see section "Download"). If you have done this, you can also select "Run anyway".

### Firewall Clearance

_TODO_

# Subsequent starts

After the first start, the web user and encryption data is stored in the same directory as the Gamcro executable. The order should now look something like this:

![Gamcro Verzeichnis](https://github.com/CmdrVasquess/gamcro/blob/main/doc/gamcro-dir.png)

When Gamcro is now started, the passphrase must be entered. The other steps that were carried out during the first start are now no longer necessary.

As long as no problems occur, the rest of the section "Further starts" can be skipped. However, if you want to know what the files are all about, you are welcome to read on here.

- `auth.txt`: This is where the web user and their password are stored. To ensure that the password remains secret, it is not stored in plain text. Instead, it is stored in the file as a so-called "salted hash". If you forget your password, you will not be able to find it again in this file. In this case, it is easiest to delete the file 'auth.txt' and create it again the next time Gamcro is started.

- `cert.pem`: This is a self-signed X.509 certificate that Gamcro has generated itself. It is required for the encryption of the connection to the web browser. The Common Name (CN) is set by Gamcro to "JV:Gamcro". However, since other programs can easily issue self-signed certificates with this CN, the CN is not of great interest. - To ensure that the browser really connects to Gamcro, another procedure is used (see below).

- `key.pem`: This is the private key for the above X.509 certificate. To prevent this key from being used by other programs, it is encrypted with the passphrase.

# Connect with your Web Browse

Gamcro has a user interface that can be used via any modern web browser. Because Gamcro runs on a computer in your network, the address used to access Gamcro in the browser is somewhat unusual. Instead of a comparatively legible name, such as `https://github.com/`, the address consists of numbers. In the picture above this is `https://192.168.122.73:9420/` - not very nice. But once you have opened the Web GUI in your browser, you can bookmark it and easily access it again.

If you use a tablet or a smart phone with a QR code scanner, you can have a QR code displayed in the terminal, which makes it even easier to connect to the Web GUI. To display the QR code, one must use the flag `-qr` at the start.

With the Basic Auth login, a random code is now displayed as the web page (realm) to which you log in, which you can compare with the output in the terminal. This way you can be even more sure that you are connecting to the right Gamcro server.

![Gamcro Realm abgleichen](https://github.com/CmdrVasquess/gamcro/blob/main/doc/gamcro-realm.png)

# The Gamcro Web GUI
_TODO_

# Special Setups
_TODO_

- Multi Client
- Non-Local Network
- Bring your own certificate

---
_Translated with www.DeepL.com/Translator (free version)_