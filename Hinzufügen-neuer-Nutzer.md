In google als als fsrfb4@googlemail anmelden
Neuen Benutzer mit SICHEREM Passwort hier erstellen
https://console.firebase.google.com/u/1/project/e-key-manager/authentication/users 


***

Für die Verbindung muss ein Zertifikat in Windows installiert werden.
## Erstellung
Dieses muss per SSH erstellt werden auf dem Hetzner Server

`<Name>` muss durch eine Bezeichnung ersetzt werden

1. `cd /CertificateAuthCA`
2. `openssl genrsa -des3 -out <Name>.key 2048` - PEM Passphrase wird festgelegt
3. `openssl req -new -key <Name>.key -out <Name>.csr` - Challenge Passwort festlegen
4. `openssl x509 -req -days 365 -in <Name>.csr -CA fb4ca.crt -CAkey fb4ca.key -set_serial 01 -out <Name>.crt` - Passphrase von fb4ca.key aus Passwortmanager eintragen
5. `openssl pkcs12 -export -out <Name>.pfx -inkey <Name>.key -in <Name>.crt -certfile fb4ca.crt` - Ein Export Passwort muss festgelegt werden
6. Danach muss die erstellte .pfx Datei über SFTP runtergeladen werden (oder halt cat und dann kopieren und einfügen)

## Installation
1. Die .pfx Datei selber runterladen oder von einem freundlichen admin bereitgestellt bekommen
2. Die Datei kann dann noch unbenannt werden damit man weiß, dass das Zertifikat vom FSR Hetzner Server stammt.
3. Installationsmanager durch Doppelklick auf Datei aufrufen und folgen <img width="525" height="510" alt="image" src="https://github.com/user-attachments/assets/691323f7-d284-4398-b1ab-71adc2fc3b07" />
4. Es wird nach Passwort gefragt, hier das "Export Password" für das jeweilige Zertifikat eintragen (Passwortmanager)
5. admin.ekey.fsrfb4.de aufrufen im Browser und das Zertifikat auswählen.