# Traduzioni nomi USDA (it, fr, es, de, pt-BR): aggiornamento 29 novembre 2026

`usda_2026.json` contiene 13.402 voci. Gli altri database (CIQUAL, BLS, UK, CREA, TACO) sono gia' disponibili in sei lingue. I lotti USDA sono da 298 voci, salvo il lotto finale.

## Stato

- **output/**: presenti tutti i 45 lotti (01-45).
- **Completamento**: lotti 01-45 tradotti in italiano, francese, spagnolo, tedesco e portoghese brasiliano.
- **Lotto 44**: 298/298 ID; controllo strutturale superato: nessun ID mancante o extra, cinque campi lingua non vuoti, JSON valido.
- **Lotto 45**: 290/290 ID; controllo strutturale superato: nessun ID mancante o extra, cinque campi lingua non vuoti, JSON valido.
- I controlli strutturali non equivalgono a revisione madrelingua. Per i lotti 44 e 45 non e' stata eseguita una revisione linguistica indipendente.
- Lo script `validate_names.py` non e' stato eseguito in questo ambiente: la verifica riportata sopra e' un controllo strutturale diretto dei file.

## Passi successivi

1. Dalla radice del repository, eseguire `python3 -I lavoro_traduzioni_usda/prepara_traduzioni_usda.py` per generare `traduzioni_usda.json`.
2. Eseguire `python3 -I unisci_traduzioni_nomi.py usda_2026.json traduzioni_usda.json it,fr,es,de,pt`.
3. Controllare che i campi preesistenti non siano cambiati e verificare il risultato dell'unione.
4. Aggiornare `README_USDA.md` e `DECISIONI.md` nel repository dell'app; verificare la compilazione.
5. Le traduzioni raggiungeranno gli utenti solo dopo il merge del branch dati su `main`, da cui l'app scarica il database.

Non eseguire merge su `main` senza una revisione separata e autorizzazione esplicita.
