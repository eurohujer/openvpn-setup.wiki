Welcome to the openvpn-setup wiki!

Po obnoveni vm-ky zo snapshotu dostanem novu ip ktoru treba updatnut v klient.ovpn

instalacia ovpn:
1. vytvorenie certifikacnej autority:

       1. apt-get update ; apt-get upgrade
       2. apt-get install openvpn easy-rsa  pre nainstalovanie openvpn balickov
       3. make-cadir /etc/openvpn/certs vytvorenie certificate authority adresaru pre certy
       4. ln -s openssl-1.0.0.cnf openssl.cnf vytvorenie defaultneho konfigu
       5. nastavenie defaultnych premennych openssl.cnf:
               export KEY_SIZE=4096
               export KEY_COUNTRY="SK"
               export KEY_PROVINCE="SK"
               export KEY_CITY="vidlakovo"
               export KEY_ORG="ojeb s.r.o."
               export KEY_EMAIL="me@myhost.mydomain
	"
               export KEY_OU="mojaKrasnaFirma"
               export KEY_NAME="VPNServer"