### zoznam dropletov
curl -X GET -H "Content-Type: application/json" -H "Authorization: Bearer xxx" "https://api.digitalocean.com/v2/droplets?page=1&per_page=1"

### shutdown dropletu
curl -X POST -H "Content-Type: application/json" -H "Authorization: Bearer xxx" -d '{"type":"shutdown"}' "https://api.digitalocean.com/v2/droplets/3067649/actions"

### vymazat droplet cez idcko dropletu
curl -X DELETE -H "Content-Type: application/json" -H "Authorization: Bearer xxx" "https://api.digitalocean.com/v2/droplets/3164494"

### snapshot cez id dropletu
curl -X GET -H "Content-Type: application/json" -H "Authorization: Bearer xxx" "https://api.digitalocean.com/v2/droplets/3164494/snapshots?page=1&per_page=1"

### zoznam dostupnych snapshotov
curl -X GET -H 'Content-Type: application/json' -H 'Authorization: Bearer xxx' "https://api.digitalocean.com/v2/snapshots?page=1&per_page=5"


### restore zo snapshotu
curl -X POST -H "Content-Type: application/json" -H "Authorization: Bearer xxx" -d '{"name":"zApiVytiahnutyKokot","region":"fra1","size":"s-1vcpu-1gb","image":"41423132","ssh_keys":[23683586],"backups":false,"ipv6":false,"user_data":"#!/bin/bash\n~/vpnpusher.sh","private_networking":null,"volumes": null,"tags":["vpnServer"]}' "https://api.digitalocean.com/v2/droplets"