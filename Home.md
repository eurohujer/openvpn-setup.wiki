Welcome to the openvpn-setup wiki!

Po obnoveni vm-ky zo snapshotu dostanem novu ip ktoru treba updatnut v klient.ovpn

pouzita doku:

 [https://linuxconfig.org/how-to-setup-a-vpn-with-openvpn-on-debian-9-stretch-linux#h8-openvpn-client](https://linuxconfig.org/how-to-setup-a-vpn-with-openvpn-on-debian-9-stretch-linux#h8-openvpn-client)

 [https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server](https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server)

 [https://www.digitalocean.com/community/tutorials/how-to-set-up-an-openvpn-server-on-debian-9](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-openvpn-server-on-debian-9)

[https://wiki.debian.org/OpenVPN#Installation](https://wiki.debian.org/OpenVPN#Installation)

[https://openvpn.net/community-resources/how-to/](https://openvpn.net/community-resources/how-to/)

# instalacia ovpn:
### 1. vytvorenie certifikacnej autority a klucov:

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
        6. nacitanie prave nastavenych premennych.(stale som  v /etc/openvpn/certs) source ./vars
        7. vymazat kluce ktore aj tak este nemam ./clean-all
        8. vyrobit CA kluc ./build-ca  - posledne dve otazky musia byt yes
        9. vyrobit server kluc ./build-key-server server
        10. vytvorit kriptovaci certifikat pre kriptovanie sessions. Trva hrozne dlho. openssl dhparam 4096 > /etc/openvpn/dh4096.pem
        11. nepovinne aj tak to nepouzivam. openvpn --genkey --secret /etc/openvpn/certs/keys/ta.key

### 2. vytvorenie server konfigu:
       1. v /etc/openvpn  gunzip -c /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz > /etc/openvpn/server.conf
       2. upravit umiestnenie certov:   
              ca /etc/openvpn/certs/keys/ca.crt
              cert /etc/openvpn/certs/keys/server.crt
              key /etc/openvpn/certs/keys/server.key
              dh /etc/openvpn/dh4096.pem
              nepovinne tls-auth /etc/openvpn/certs/keys/ta.key 0 # This file is secret
              cipher AES-256-CBC
              auth SHA512
              tls-cipher TLS-DHE-RSA-WITH-AES-256-GCM-SHA384:TLS-DHE-RSA-WITH-AES-128-GCM-SHA256:TLS-DHE-RSA-WITH-AES-256-CBC-SHA:TLS-DHE-RSA-WITH-CAMELLIA-256-CBC-SHA:TLS-DHE-RSA-WITH-AES-128-CBC-SHA:TLS-DHE-RSA-WITH-CAMELLIA-128-CBC-SHA
              push "redirect-gateway def1 bypass-dhcp"
              push "dhcp-option DNS 8.8.8.8"

          3. vytvorit systemoveho usera pre vpn server adduser --system --shell /usr/sbin/nologin --no-create-home openvpn
          4. server.conf mozem potom nastavit aby bezal ako "user openvpn" namiesto "user nobody"

### 3. nastavit logovanie:
       v server cnfigu:
       status /dev/null
       log         /dev/null
       log-append  /dev/null

### 4. nastavit servis a stop start check:
       1. systemctl start openvpn
       2. systemctl start openvpn@server
       3. check: systemctl status openvpn*.service
       4. nastavit automaticke startovanie:
          systemctl enable openvpn
          systemctl enable openvpn@server

### 5. vyrobit prveho a kazdeho dalsieho klienta:
       1. klientske kluce:
             cd /etc/openvpn/certs
             source ./vars
             ./build-key client1
       2. klientsky konfig:
             mkdir /etc/openvpn/clients
             cp /usr/share/doc/openvpn/examples/sample-config-files/client.conf /etc/openvpn/clients/client1.ovpn
             V nom zmenit ipcku:
               remote ipcka_vmky 1194
             user nobody
             group nogroup
             ca ca.crt
             cert client1.crt
             key client1.key
             zakomentovat tls-auth ta.key 1
             cipher AES-256-CBC
             auth SHA512
             tls-cipher TLS-DHE-RSA-WITH-AES-256-GCM-SHA384:TLS-DHE-RSA-WITH-AES-128-GCM-SHA256:TLS-DHE-RSA-WITH-AES-256-CBC-SHA:TLS-DHE-RSA-WITH-CAMELLIA-256-CBC-SHA:TLS-DHE-RSA-WITH-AES-128-CBC-SHA:TLS-DHE-RSA-WITH-CAMELLIA-128-CBC-SHA
             Pridat do klient.ovpn vsetky certy:
             <ca>
              (insert ca.crt here)
             </ca>
             <cert>
              (insert client1.crt here)
             </cert>
             <key>
              (insert client1.key here)
             </key>
       
### 6. firewall bez ktoreho to cele nepojde:
       1. Forwardovanie trafiku:
       echo 1 > /proc/sys/net/ipv4/ip_forward
       vim /etc/sysctl.conf
       net.ipv4.ip_forward=1
       2. nainstalovat uncomplicated firewall:
          sudo apt-get install ufw
          sudo ufw status
       3. nastavit fw:
          sudo vi /etc/default/ufw: DEFAULT_FORWARD_POLICY="DROP" na ACCEPT .. toto musi byt vraj
          sudo ufw disable
          sudo ufw enable
          sudo ufw default deny incoming
          sudo ufw default allow outgoing
          sudo ufw allow ssh
          sudo ufw allow 22/tcp
          ufw allow 1194/udp
          vim /etc/ufw/before.rules
           *nat
           :POSTROUTING ACCEPT [0:0] 
           -A POSTROUTING -s 10.8.0.0/8 -o eth0 -j MASQUERADE
           COMMIT
          ufw enable
          ufw status