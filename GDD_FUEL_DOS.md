# GAME DESIGN DOCUMENT (GDD) - TRUCK LOGISTICS DOS EDITION
## Documento di Specifica Tecnica e di Design (Rev. 3.0 - COMPLETO)

### 1. PARAMETRI DI PROGETTO
* **Titolo:** FuelDOS / RetroTruck Logistics
* **Piattaforma Target:** MS-DOS (32-bit via DJGPP, ottimizzato Pentium MMX)
* **Spazio Target:** Massimo 5 Floppy Disk da 1.44 MB (~7.2 MB totali)
* **REGOLA LEGALE:** Anonimizzazione totale. Marchi di fantasia (Ivacor, Duff), niente targhe o clienti reali.

### 2. STRATEGIA DEI NOMI DI FANTASIA
* **Azienda:** Adriatica Trasporti srl (Magliano di Tenna)
* **Documenti:** d-EAS (Documento Elettronico di Assistenza Simulato)
* **Flotta:** Ivacor Cargo 180 (6 marce), Duff LF 180 (6 marce), Ivacor Stratos 260 (16 marce ZF-Sim).
* **Clienti:** Generici e del territorio (es. Consorzio Agrario Montecosaro, Calzaturificio Piceno).

### 3. PROGRESSIONE: CARRIERA A PROGRESSI
* **Livello 1:** Ivacor Cargo 180 - d-EAS piccoli, tratte brevi (Mezzina 55 km/h medi).
* **Livello 2:** Duff LF 180 - Sblocco cisterna scompartata e logiche di carico/scarico.
* **Livello 3:** Ivacor Stratos 260 - d-EAS grandi, cambiata avanzata a 16 marce con l'inerzia del liquido.

### 4. IL NUOVO MODULO GESTIONALE (UFFICIO DEPOSITO)
* **3 Prodotti:** Gasolio Autotrazione, Agricolo, Riscaldamento (domanda stagionale).
* **3 Raffinerie fittizie:** Prezzi oscillanti giornalieri e quote limite di carico (es. max 10.000 litri/giorno).
* **Stoccaggio:** Serbatoi interrati limitati, espandibili investendo i guadagni delle consegne.

### 5. INTERFACCIA (Risoluzione 320x200 - DOS-SDL2)
* **In Alto:** Barra percorso (Radar ostacoli statici, semafori, stop).
* **Met… Superiore:** Display X-Ray cisterna (Fluttuazione liquido in tempo reale).
* **Met… Inferiore:** Scorrimento strada 2D a parallasse (Profilo camion).
* **In Basso:** Cruscotto, contagiri, marce (ZF 16 marce simulato), d-EAS e spie diagnostiche.
