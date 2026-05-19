# 🏛️ Installazione Apache OpenMeetings

Questa sezione descrive la procedura dettagliata per il deployment di Apache OpenMeetings su Linux Mint, configurando l'ambiente Java e il database MariaDB dedicato.

---

## 1. Installazione delle Dipendenze di Sistema
Prima di scaricare i binari, è necessario installare l'ambiente di runtime Java (JRE/JDK 17) e il database server.

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk mariadb-server curl wget