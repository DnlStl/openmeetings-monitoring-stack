# 🚀 Enterprise Meeting & Monitoring Infrastructure

Benvenuto nella documentazione tecnica ufficiale per il deployment e il monitoraggio proattivo della piattaforma di web-conferencing.

---

## 🛠️ Architettura dello Stack Unificato

| Componente | Ruolo / Funzione | Stack Tecnologico | Modalità / Porta |
| :--- | :--- | :--- | :--- |
| **Apache OpenMeetings** | Servizio core di web-conferencing | Java 17 / Tomcat | Nativo (`5080` HTTP) |
| **MariaDB Server** | Database relazionale per persistenza utenti | Docker Container | Portato (`3306` TCP) |
| **Uptime Kuma** | Monitoraggio proattivo degli endpoint | Docker Container | Portato (`3001` HTTP) |
| **Watch Your LAN** | Scanner ARP di rete per tracciamento client | Docker Container | Host Mode (`8840` HTTP) |
| **Prometheus** | Time-series database per metriche hardware | Docker Container | Portato (`9090` HTTP) |
| **Grafana** | Dashboard centralizzata per analisi dati | Docker Container | Portato (`3000` HTTP) |

---

## 📋 Requisiti di Sistema del Server Target
* **OS Consigliato:** Linux Mint 22 (Zena) / Ubuntu Server 24.04 LTS (Noble)
* **Container Runtime:** Docker Engine + Docker Compose Plugin nativi
