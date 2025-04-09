Diese Anleitung beschreibt, wie die Smart Village App Backend-Logik mit Unterstützung der Smart Village Solutions SVS GmbH auf einem eigenen Server betrieben werden kann. Grundlage ist ein von uns bereitgestelltes **Docker-Setup**, das alle erforderlichen Dienste automatisch startet und aktuell hält.

---

## ✅ Voraussetzungen

Der Server sollte folgende Voraussetzungen erfüllen:

### Systemanforderungen

| Komponente       | Empfehlung                                 |
|------------------|--------------------------------------------|
| Betriebssystem   | Ubuntu 22.04 LTS oder vergleichbares Linux |
| Zugriff          | SSH-Zugriff mit Root- oder Sudo-Rechten    |
| Speicherplatz    | min. 100 GB freier Speicher                 |
| RAM              | ab 12 GB empfohlen                          |
| vCPU              | ab 4 empfohlen                          |

### Software

| Software         | Version / Info            |
|------------------|---------------------------|
| Docker           | ≥ 20.10.x                 |
| Docker Compose   | v2.x (z. B. `docker compose`) |
| Optionale Tools  | `curl`, `git`             |


### Netzwerk- und DNS-Anforderungen

Damit wir das System einrichten und unter einer Domain betreiben können, benötigen wir zudem folgende Voraussetzungen und Informationen:

*Statische öffentliche IP-Adresse des Servers*
Diese IP-Adresse muss dauerhaft erreichbar sein. Sie wird benötigt, um die Domain korrekt auf den Server zu verweisen.

*Domain mit Wildcard-Subdomain*
Eine eigene Domain (z. B. app-name.de), die auf die Server-IP zeigt, sowie ein Wildcard-DNS-Eintrag (*.app-name.de) müssen eingerichtet sein. So können wir z. B. Dienste wie admin.app-name.de oder api.app-name.de korrekt erreichbar machen.

*Offene Ports 80 und 443 (HTTP/HTTPS)*
Diese Ports müssen ggf. in den Server-Firewall freigegeben sein, damit der Reverse Proxy Anfragen empfangen und SSL-Zertifikate über Let's Encrypt verwalten kann.

---

## 🚀 Bereitstellung durch uns

Wir liefern:

- Eine vorgefertigte `docker-compose.yml`
- Eine `.env`-Datei mit konfigurierbaren Variablen
- Zugriff auf unsere Docker-Images über unsere Registry

---

## ⚙️ Beispiel-Setup

---

```bash
# Schritt 0: System aktualisieren und benötigte Pakete installieren
apt update && apt upgrade -y
apt install -y git curl docker.io docker-compose-plugin

# Docker aktivieren und beim Systemstart automatisch starten
systemctl enable docker
systemctl start docker

# Schritt 1: Repository klonen oder Paket entpacken
git clone https://github.com/smart-village-solutions/sva-docker-setup.git
cd sva-docker-setup

# Schritt 2: Umgebungsvariablen konfigurieren
cp .env.example .env
nano .env
# Die hier einzufügenden Daten erhalten Sie auf einem verschlüsselten Kanal. 

# Schritt 3: Dienste starten
docker compose up -d 
```
---

Ab diesem Punkt übernimmt das von uns bereitgestellte Docker-Setup automatisch den vollständigen Betrieb der Smart Village App Backend-Logik:

- Die definierten Container (z. B. Backend, Datenbank, Admin-UI) werden durch das `docker-compose.yml` automatisch gestartet und im laufenden Betrieb verwaltet.
- Falls vereinbart, übernehmen wir zusätzlich die **Überwachung des Systems** (z. B. Verfügbarkeit, Logs, Auslastung) und stehen bei Fragen oder Problemen jederzeit zur Verfügung.

Damit bleibt der technische Aufwand für den Betrieb auf Kundenseite minimal – bei gleichzeitig maximaler Kontrolle und Aktualität des Systems.

Alternative Setups sind nach Absprache möglich. 


