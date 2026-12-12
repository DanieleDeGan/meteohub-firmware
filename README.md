# meteohub-firmware

Firmware pubblicati per l'hub della stazione meteo (`MeteoHub_S3`, sorgenti in
[ESP32-Workspace](https://github.com/DanieleDeGan/ESP32-Workspace)).

- `manifest.json` (servito da GitHub Pages) dice, per ogni variante, qual è
  l'ultima versione, dove scaricarla, quanto è grande e la sua impronta SHA-256.
- I `.bin` stanno nelle **Releases** di questo repository.
- Il manifest è **firmato** (ECDSA P-256): gli hub accettano solo versioni
  firmate con la chiave privata, che non è qui. HTTPS protegge il trasporto,
  la firma dice chi ha pubblicato.

I binari pubblicati qui sono compilati **senza** `secrets.h`: non contengono
credenziali. Le credenziali vivono nella memoria di ogni scheda.
