# FortiOS Config Generator

En enkel nettside som lager CLI-konfigurasjon for FortiGate med FortiOS 7.6. Alt kjører lokalt i nettleseren, og det trengs ingen server eller byggesteg. Konfigurasjon og passord sendes ikke noe sted. Siden henter bare skrifttyper fra Google Fonts, og uten nett brukes systemets skrifttyper.

## Faner

- **IPsec site-to-site**: route-based tunnel med IKEv1/IKEv2, flere subnett og blackhole-ruter. Valgfritt SD-WAN, BGP og NAT for overlappende nett.
- **Interface / VLAN / DHCP**: VLAN-grensesnitt med DHCP-server og internett-policy. Har eget valg for FortiAP/FortiSwitch-nett med CAPWAP, auto-godkjenning, NTP og DHCP option 138.
- **FortiAP**: zero-touch-oppsett der AP-grensesnittet legges til under *NTP: Listen on interfaces*. NTP kreves for FortiLink-enheter, både AP-er og switcher. Fanen har også egne profiler for FAP-231F, 431F, 221K og 231K. Dekker SSID-er (WPA2/WPA3/OWE/Enterprise), DARRP, band steering, 802.11r/k/v og kanallister som følger valgt kanalbredde.
- **Utgående regler**: sikker baseline for trafikk ut mot internett. Blokkerer kjente trusler (ISDB) øverst, begrenser DNS, DoT, SMTP/25 og NTP til godkjente kilder, og gir egne regler for klienter (alle porter med app control, IPS, DNS-filter og webfilter), servere (bare oppdateringskilder og ISDB-tjenester), gjest og IoT. Avslutter med avvis og logging. App control starter i monitormodus, og kundeunntak kan legges i en egen app-profil per kunde.

Hver fane gir tre visninger: utrullingsskript, angre-skript og oppsummering. Du kan også velge VDOM, ta backup (revisjon) før endring og slå på auto-revert.

## Bruk

### Last ned med git clone

```bash
git clone https://github.com/ebakke84/fortinet-web-gui.git
cd fortinet-web-gui
```

Har du satt opp SSH-nøkkel mot GitHub, kan du bruke SSH i stedet:

```bash
git clone git@github.com:ebakke84/fortinet-web-gui.git
```

Hent siste versjon senere med:

```bash
git pull
```

### Åpne siden

Åpne `index.html` direkte i nettleseren:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows (PowerShell)
start index.html
```

Du kan også kjøre en enkel lokal webserver og gå til <http://localhost:8000>:

```bash
python3 -m http.server 8000
```

### Publiser på nett

Slå på GitHub Pages under **Settings → Pages → Deploy from a branch → `main` / root**. Siden blir da tilgjengelig på <https://ebakke84.github.io/fortinet-web-gui/>.

### Kjør på egen server

Se [deploy/README.md](deploy/README.md) for oppsett med nginx bak Cloudflare (Full (strict)), ekte klient-IP og brannmur låst til Cloudflare. Ferdige nginx-filer ligger i [`deploy/nginx/`](deploy/nginx/).

## Forbehold

Kontroller alltid generert config i et testmiljø før produksjon. Enkelte kommandoer bør sjekkes mot FortiOS-versjonen din, særlig `set type 221K`, som krever en nyere 7.6-patch.
