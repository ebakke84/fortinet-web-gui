# Drift på egen server (nginx bak Cloudflare)

Slik kjører du siden på en Ubuntu-server med nginx, med Cloudflare foran i SSL-modus **Full (strict)**. Siden er én statisk fil, så du trenger ingen container, byggesteg eller omstart ved oppdatering.

Bytt ut `config.example.com` med ditt eget vertsnavn i alle steg.

## 1. Hent koden

```bash
sudo git clone https://github.com/ebakke84/fortinet-web-gui.git /var/www/fortinet-web-gui
```

## 2. Sertifikat

Full (strict) krever et gyldig sertifikat på serveren. Har du allerede et Cloudflare Origin-sertifikat for domenet (gjerne et wildcard), kan du bruke det. Ellers lager du et under **SSL/TLS → Origin Server → Create Certificate** og lagrer det på serveren. Eksempelfilene bruker disse stiene:

- `/etc/ssl/cloudflare.pem`
- `/etc/ssl/private/cloudflare.key` (rettigheter `600`)

## 3. nginx

Kopier filene fra `deploy/nginx/`:

```bash
sudo cp /var/www/fortinet-web-gui/deploy/nginx/fortinet-web-gui.conf /etc/nginx/sites-available/fortinet-web-gui
sudo nano /etc/nginx/sites-available/fortinet-web-gui     # sett ditt vertsnavn og dine sertifikatstier
sudo ln -s /etc/nginx/sites-available/fortinet-web-gui /etc/nginx/sites-enabled/
```

Ekte klient-IP fra Cloudflare settes på http-nivå og gjelder alle sider på serveren. Sjekk først om dette allerede finnes:

```bash
sudo grep -Rn "set_real_ip_from" /etc/nginx/
```

Gir kommandoen ingen treff, kopierer du filen:

```bash
sudo cp /var/www/fortinet-web-gui/deploy/nginx/cloudflare-realip.conf /etc/nginx/conf.d/
```

Webroten er selve git-klonen, så eksempelfilen serverer bare `/` (som gir `index.html`). Alt annet i repoet gir 404, også `.git`, `README.md`, `deploy/` og filer som kommer til senere. nginx-filen ligger i `/etc/nginx/`, utenfor repoet, så `git pull` endrer den aldri.

Test og last inn:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 4. Test på serveren

```bash
curl -kI --resolve config.example.com:443:127.0.0.1 https://config.example.com
curl -kI --resolve config.example.com:443:127.0.0.1 https://config.example.com/.git/config
curl -kI --resolve config.example.com:443:127.0.0.1 https://config.example.com/deploy/README.md
```

Den første skal svare `200`, og de to andre `404`. Kjør testene på serveren, ikke på PC-en.

## 5. Cloudflare

- **DNS:** A-post for vertsnavnet med serverens IP, med proxy på (oransje sky). En CNAME virker også, men målet må peke på denne serveren.
- **SSL-modus:** står ikke domenet på Full (strict) som standard, lager du en regel for vertsnavnet under **Rules → Configuration Rules** med SSL satt til *Full (strict)*. Uten den gir siden feil **522**, selv om serveren svarer lokalt.

## 6. Lås brannmuren til Cloudflare

Med Full (strict) kobler Cloudflare seg bare til port 443. Tillat 443 bare fra Cloudflares nett, så ingen kan gå direkte mot serverens IP:

```bash
for ip in $(curl -fsS https://www.cloudflare.com/ips-v4) $(curl -fsS https://www.cloudflare.com/ips-v6); do sudo ufw allow proto tcp from "$ip" to any port 443 comment 'Cloudflare HTTPS'; done
sudo ufw status | grep -c "Cloudflare HTTPS"      # skal være 22
```

Når alle 22 er på plass, fjerner du eventuelle åpne regler:

```bash
sudo ufw delete allow 80/tcp
sudo ufw delete allow 443/tcp
sudo ufw status numbered
```

Sørg for at SSH-regelen står igjen. Ufw logger til `/var/log/ufw.log`, eller `sudo journalctl -k | grep UFW`.

Merk:
- **Docker-porter går forbi ufw.** Bind containere til `127.0.0.1` hvis de bare skal nås via nginx.
- **Andre vertsnavn på serveren:** et vertsnavn som går på Flexible, bruker port 80 og slutter å virke når porten stenges. Sett det til Full (strict) først.
- **Cloudflare endrer IP-listen sjelden.** Ved endringer oppdaterer du `cloudflare-realip.conf` og kjører ufw-løkken på nytt.

## Oppdatering

```bash
sudo git -C /var/www/fortinet-web-gui pull --ff-only
```

## Fallgruver

- **Feil 522:** Cloudflare når ikke serveren. Sjekk at DNS peker på riktig server, at vertsnavnet har Full (strict), og at port 443 er åpen for Cloudflare. `set_real_ip_from` kan ikke gi 522.
- **`unknown directive "sudo"` i `nginx -t`:** en kommando med heredoc er limt inn i en editor i stedet for i terminalen. Lim inn bare selve konfigurasjonen i nano.
- **`grep -r` finner ingenting i `sites-enabled`:** filene der er lenker, og `grep -r` følger dem ikke. Bruk `grep -R`.

## Neste steg (valgfritt)

Alle Cloudflare-kunder deler de samme IP-ene. Vil du at bare ditt eget domene skal nå serveren, slår du på **Authenticated Origin Pulls** og legger til `ssl_verify_client on;` med Cloudflares CA-sertifikat i nginx.
