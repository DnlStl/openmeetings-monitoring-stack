# 🚀 Enterprise Meeting & Monitoring Infrastructure

Benvenuto nella documentazione tecnica ufficiale per il deployment e il monitoraggio proattivo della piattaforma di web-conferencing.

Questo portale raccoglie tutte le procedure operative per installare, configurare e mettere in sicurezza l'intero stack infrastrutturale.

---

## 🛠️ Architettura del Sistema

L'infrastruttura è progettata per essere resiliente, integrando servizi core self-hosted e un sistema di alerting in tempo reale.

| Componente | Ruolo / Funzione | Stack Tecnologico | Porta di Rete |
| :--- | :--- | :--- | :--- |
| **Apache OpenMeetings** | Servizio core di web-conferencing e stanze virtuali | Java 17 / Apache Tomcat | `5080` (HTTP) |
| **MariaDB Server** | Database relazionale per la persistenza di utenti e stanze | MySQL Engine | `3306` (TCP) |
| **Uptime Kuma** | Monitoraggio proattivo dello stato dei servizi e delle porte | Node.js / Docker Container | `3001` (HTTP) |
| **Telegram Notification Bot** | Ricezione istantanea degli avvisi di downtime / recovery | Telegram Bot API | Outbound (HTTPS) |

---

## 📋 Requisiti di Sistema dell'Ambiente
* **OS Consigliato:** Linux Mint 22 (Zena) / Ubuntu Server 24.04 LTS (Noble)
* **Privilegi:** Accesso root o utente configurato nel file `sudoers`
* **Container Runtime:** Docker Engine installato e configurato per l'utente locale

---

## 🗺️ Mappa della Guida
Utilizza la barra di navigazione superiore o laterale per muoverti tra le sezioni:
1. **Apache OpenMeetings**: Installazione dei binari Java, setup del database e configurazione del servizio di sistema.
2. **Uptime Kuma Setup**: Deployment del container di monitoraggio tramite Docker.
3. **Telegram Alerting**: Creazione del bot con `@BotFather` e aggancio delle notifiche push.