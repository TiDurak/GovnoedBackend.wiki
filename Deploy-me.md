# Deploy

This project is **not recommended for self-hosting or independent deployment**. However, since we live in a free world and this code is open source, well... I can't stop you.

## 1. Clone repo in /var/
```
cd /var
sudo git clone github.com/tidurak/GovnoedWeb
```
## 2. Set up the `.env` file in the root directory of the project
```
cd GovnoedWeb
sudo touch .env
```
then in `.env`:
```bash
PROMO_DATABASE_PATH="path/to/debilbot/redeem_keys.db"
CARDS_DATABASE_PATH="path/to/debilbot/economics.db"

GWEB_HTTP_ADDRESS="127.0.0.1" # OPTIONAL
GWEB_HTTP_PORT="8080"

GPROMO_HTTP_PORT="8000" # DON'T TOUCH THIS
GUITEMS_HTTP_PORT="8001" # DON'T TOUCH THIS

DISCORD_CLIENT_ID="discord-client-id"
DISCORD_CLIENT_SECRET="discord-client-secret"
DISCORD_REDIRECT_URL="http://localhost:8080/oauth/callback" # or "example.com/oauth/callback" if running on server
```
## 3. Run `make build` in each microservice.
## 4. Move the `GovnoedWeb` binary from `bin/` to `GovnoedWeb/`. Otherwise, the assets from `static/` will not be served correctly.
## 5. Configure all systemd services based on this example:
`sudo nano /etc/systemd/system/govnoed-web.service`
```
Description=Govnoed Web
After=network.target

[Service]
Type=simple

User=govnoed
Group=govnoed

WorkingDirectory=/var/GovnoedBackend/services/GovnoedWeb
EnvironmentFile=/var/GovnoedBackend/.env
ExecStart=/var/GovnoedBackend/services/GovnoedWeb/govnoed-web-linux-amd64

Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```
## 6. Start and enable all services with:

```bash
sudo systemctl enable govnoed-...
sudo systemctl start govnoed-...
```
## 7. Check
```
sudo systemctl status govnoed-...
```