# WAF-Lab

Eine kleine Spielwiese, um verschiedene Web Application Firewalls gegen eine
absichtlich verwundbare App (DVWA) zu testen. Jede WAF läuft als eigenes
Docker-Profil davor, das Backend bleibt immer gleich.

Mit dabei:

- **ModSecurity** (OWASP CRS, nginx)
- **Coraza** (Caddy)
- **BunkerWeb**
- **NAXSI** (selbst gebaut, siehe `waf-naxsi/`)

## Vorbereitung

Die WAFs terminieren HTTPS und brauchen dafür ein Zertifikat. Das ist nicht im
Repo (selbstsigniert, gehört da nicht rein), also einmal selbst erzeugen:

```bash
mkdir -p certs
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout certs/server.key -out certs/server.crt \
  -days 365 -subj "/CN=localhost"
```

## Starten

Immer genau eine WAF über ihr Profil starten:

```bash
docker compose --profile modsec    up   # ModSecurity
docker compose --profile coraza    up   # Coraza
docker compose --profile bunkerweb up   # BunkerWeb
docker compose --profile naxsi     up   # NAXSI
```

Danach erreichbar:

- WAF (HTTPS): https://localhost:8443
- DVWA direkt (ohne WAF, zum Vergleichen): http://localhost:8000

Stoppen mit `docker compose --profile <name> down`.

## Hinweis

DVWA ist mit Absicht unsicher und die Passwörter in der `docker-compose.yml`
sind Demo-Werte. Das Ganze gehört in eine lokale Testumgebung – nichts davon ins
Internet stellen.
