# Passaggio di consegne — traduzioni USDA per Ketorbit

**Aggiornato il 29 novembre 2026 — stato verificato sul branch `ccr-820dac60-h69k63`.**

## Perimetro

- Repository: `flakkio-maker/easyketo-ciqual-data`
- Branch: `ccr-820dac60-h69k63`
- Lingue: italiano (`it`), francese (`fr`), spagnolo (`es`), tedesco (`de`), portoghese brasiliano (`pt`).
- Non modificare `main`, non fare merge senza autorizzazione esplicita e non intervenire sul repository Android `flakkio-maker/EasyKeto`.

## Stato completato

- Tutti i 45 lotti sono presenti in `lavoro_traduzioni_usda/output/`.
- Creato `traduzioni_usda.json` nella radice: **13.402 record**, ID continui da 0 a 13.401.
- Ogni record contiene `fonte` e i cinque campi lingua. Verifica automatica del file aggregato: zero ID mancanti e zero record incompleti.
- Eseguito `unisci_traduzioni_nomi.py`: **13.402 voci e 67.010 campi di traduzione aggiunti** a `usda_2026.json`.
- GitHub Actions ha completato con successo assemblaggio e integrazione.
- Aggiornati `README_USDA.md` e `lavoro_traduzioni_usda/README.md`.
- Nessun merge su `main`; il risultato è disponibile solo sul branch indicato.

## File principali

- `usda_2026.json`: database integrato con `nome_it`, `nome_fr`, `nome_es`, `nome_de`, `nome_pt`.
- `traduzioni_usda.json`: sorgente delle traduzioni con nome originale `fonte` e cinque lingue.
- `lavoro_traduzioni_usda/output/out_usda_NN.json`: output dei 45 lotti.
- `lavoro_traduzioni_usda/prepara_traduzioni_usda.py`: genera il file aggregato.
- `unisci_traduzioni_nomi.py`: controlla la corrispondenza della fonte e integra solo i campi lingua mancanti.
- `.github/workflows/assemble-usda-translations.yml`: workflow di assemblaggio e integrazione automatica sul branch.

## Qualità e prossimi passi

I controlli eseguiti dimostrano copertura degli ID, JSON valido, presenza delle cinque lingue e corrispondenza dei nomi originali durante l'unione. **Non equivalgono a una revisione linguistica indipendente madrelingua**: eventuali controlli terminologici e di naturalezza restano un'attività di qualità separata.

Prima della pubblicazione:
1. eseguire una revisione linguistica a campione, dando priorità ai termini alimentari ambigui e ai lotti che avevano richiesto correzioni;
2. verificare il diff del database e la compatibilità con il consumer dell'app;
3. aggiornare la documentazione nel repository Android solo dopo aver verificato i percorsi e mantenendo separato il lavoro;
4. procedere al merge del branch dati su `main` solo con autorizzazione esplicita.

## Regola operativa

Non dichiarare una revisione linguistica completata sulla sola base dei controlli strutturali. Non sovrascrivere gli input originali. Conservare il portoghese brasiliano e i nomi originali inglesi come fallback.
