In google als als fsrfb4@googlemail anmelden
Neuen Benutzer mit SICHEREM Passwort hier erstellen
https://console.firebase.google.com/u/1/project/e-key-manager/authentication/users 


***

Für die Verbindung muss ein Zertifikat in Windows installiert werden.
Dieses muss per SSH erstellt werden auf dem Hetzner Server

`<Name>` muss durch eine Bezeichnung ersetzt werden

1. `cd /CertificateAuthCA`
2. `openssl genrsa -des3 -out <Name>.key 2048`
3. `openssl req -new -key <Name>.key -out <Name>.csr`
4. `openssl x509 -req -days 365 -in <Name>.csr -CA fb4ca.crt -CAkey fb4ca.key -set_serial 01 -out <Name>.crt`
5. `openssl pkcs12 -export -out <Name>.pfx -inkey <Name>.key -in <Name>.crt -certfile fb4ca.crt`