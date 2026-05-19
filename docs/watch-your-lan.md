```markdown
# 🛡️ Monitoraggio di Rete con Watch Your LAN

**Watch Your LAN** è un software leggero che esegue una scansione ARP continua della rete locale del server per identificare ogni host connesso e registrare la cronologia dei dispositivi.

---

## 🕵️‍♂️ Funzionalità in Produzione

Nel nostro ecosistema, questo strumento serve a garantire che durante lo svolgimento dei meeting non ci siano intrusioni o dispositivi sconosciuti che saturino la banda della stessa sottorete del server.

* **Scansione ARP:** Rilevamento immediato basato sull'indirizzo MAC.
* **Interfaccia Web:** Raggiungibile sulla porta `8840` del server.
* **Alerting:** Possibilità di marcare i dispositivi come "conosciuti" e ricevere avvisi se si connette un dispositivo non autorizzato.

---

## ⚙️ Configurazione Post-Installazione

1. Apri il browser e vai su `http://<IP_DEL_SERVER>:8840`.
2. Nella dashboard vedrai l'elenco di tutti gli IP e i MAC address rilevati nella sottorete dell'interfaccia configurata.
3. Seleziona i tuoi dispositivi noti (il tuo PC, il router, il server stesso) e assegna loro un nome descrittivo spuntando la voce **Known**.
4. In questo modo, qualsiasi nuovo host che tenterà un attacco o una scansione della LAN verrà evidenziato immediatamente come **Unknown**.