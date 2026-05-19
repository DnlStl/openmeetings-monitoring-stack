# 🐻 Deployment Uptime Kuma (Docker Compose)

Uptime Kuma viene eseguito all'interno di un container isolato per monitorare costantemente lo stato dei servizi di rete e l'istanza di OpenMeetings.

---

## 📄 Il file docker-compose.yml

Crea una cartella dedicata sul server ed esponi il servizio sulla porta `3001`:

```yaml
version: '3.8'

services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    container_name: uptime-kuma
    volumes:
      - uptime-kuma:/app/data
    ports:
      - "3001:3001"
    restart: always

volumes:
  uptime-kuma: