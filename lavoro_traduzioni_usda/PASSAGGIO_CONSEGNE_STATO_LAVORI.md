# Passaggio di consegne — traduzioni USDA per Ketorbit

**Aggiornato il 28 novembre 2026 — stato verificato direttamente sul branch `ccr-820dac60-h69k63`.**

## Repository e perimetro

- Repository: `flakkio-maker/easyketo-ciqual-data`
- Branch di lavoro: `ccr-820dac60-h69k63`
- Cartella: `lavoro_traduzioni_usda/`
- Lingue da produrre per ogni voce: italiano (`it`), francese (`fr`), spagnolo (`es`), tedesco (`de`) e portoghese brasiliano (`pt`).
- Non modificare `main`, non fare merge e non intervenire sul repository Android `flakkio-maker/EasyKeto`.
- Tutto il lavoro va eseguito su questo branch, con commit frequenti e verificabili.

## Stato effettivo verificato

Sono presenti 45 file di input, da `input/in_usda_01.json` a `input/in_usda_45.json`.

In `output/` risultano presenti 33 lotti completi come file:
- `01–28`
- `30–32`
- `34–35`

In `output_parziali/` è presente un solo file:
- `out_usda_29.json`, con **44 voci** già tradotte.

Quindi, allo stato della verifica:
- **33/45 lotti** sono già in `output/`;
- il lotto **29 è a 44 voci** e deve essere completato;
- i lotti **33 e 36–45** devono ancora essere prodotti integralmente;
- restano da completare **12 lotti** (11 da iniziare e il 29 parziale).

Attenzione: “completo” qui indica la presenza del file di output secondo lo stato del repository. Non equivale automaticamente a revisione linguistica madrelingua o a validazione locale appena rieseguita. Prima di dichiarare concluso un lotto, controllare copertura degli ID, cinque lingue non vuote e JSON valido.

## Prossime azioni — ordine operativo

1. **Riprendere il lotto 29** da `input/in_usda_29.json`: conservare le 44 traduzioni già presenti nel parziale, tradurre tutti gli ID mancanti, verificare che l'insieme degli ID coincida esattamente con l'input e che ogni ID abbia `it`, `fr`, `es`, `de`, `pt`. Salvare il risultato completo in `output/out_usda_29.json` e rimuovere il parziale solo dopo aver verificato il file definitivo.
2. **Completare i lotti 33 e 36–45**, uno per volta o in parallelo solo se ogni agente lavora su file/cartelle separati. Non condividere lo stesso file di output tra agenti e non sovrascrivere traduzioni già esistenti.
3. Per ogni lotto, leggere e rispettare integralmente `ISTRUZIONI_DB.md`: struttura dei nomi, ordine dei segmenti, glossario, maiuscole, termini tecnici, marchi e uso del portoghese brasiliano. Non inventare dettagli alimentari assenti dalla fonte.
4. Per ogni lotto, generare JSON UTF-8 valido con struttura:
   ```json
   {
     "ID": {
       "it": "…",
       "fr": "…",
       "es": "…",
       "de": "…",
       "pt": "…"
     }
   }
   ```
   Le chiavi devono essere gli ID originali, senza omissioni o aggiunte.
5. Validare ciascun lotto con lo script del repository:
   ```bash
   python3 -I lavoro_traduzioni_usda/validate_names.py lavoro_traduzioni_usda/input/in_usda_NN.json lavoro_traduzioni_usda/output/out_usda_NN.json it,fr,es,de,pt
   ```
   Adattare `NN` al lotto in lavorazione. Risolvere tutti gli errori fino a **0 problemi**. Se il percorso di esecuzione differisce, verificare il README e usare il percorso effettivo dello script senza modificare arbitrariamente i file.
6. Committare progressivamente i lotti completati e aggiornare `lavoro_traduzioni_usda/README.md` con numeri reali, non stimati. Non dichiarare un lotto completo prima della verifica.
7. **Audit finale 45/45**:
   - tutti i 45 input hanno un corrispondente output definitivo;
   - nessun lotto mancante o duplicato;
   - ID output = ID input per ogni lotto;
   - ogni voce contiene tutte e cinque le lingue con stringhe non vuote;
   - JSON valido, nessuna chiave duplicata, nessun residuo parziale;
   - esecuzione riuscita dello script di validazione su tutti i lotti.
8. Solo dopo l'audit completo, eseguire dalla radice del repository:
   ```bash
   python3 -I lavoro_traduzioni_usda/prepara_traduzioni_usda.py
   python3 -I unisci_traduzioni_nomi.py usda_2026.json traduzioni_usda.json it,fr,es,de,pt
   ```
   Verificare che i campi preesistenti non vengano alterati e che il risultato sia coerente. Aggiornare la documentazione prevista (`README_USDA.md` e `DECISIONI.md` dell'app) solo se rientra nel perimetro autorizzato e dopo aver verificato i percorsi effettivi.

## Standard di qualità

- Traduzioni naturali ma fedeli alla nomenclatura delle tabelle nutrizionali.
- Conservare l'ordine e la granularità delle descrizioni originali.
- Non tradurre marchi e nomi propri; tradurre le specifiche descrittive.
- Coerenza terminologica tra le voci dello stesso lotto e con il glossario.
- `pt` deve essere portoghese del Brasile, non portoghese europeo.
- Non alterare gli input originali.
- Non sostituire una validazione strutturale con una dichiarazione di qualità linguistica: eventuali dubbi terminologici vanno annotati e verificati.

## Regola per gli agenti che riprendono il lavoro

Prima di scrivere, rileggere questo documento, `README.md` e `ISTRUZIONI_DB.md`; verificare lo stato attuale del branch perché il repository può essere stato aggiornato dopo questa fotografia. Proseguire dal primo ID mancante, preservare il lavoro già committato, scrivere sul branch indicato e lasciare il repository in uno stato riprendibile. L'obiettivo è completare e verificare il **100% dei 45 lotti**, non limitarsi a produrre file apparentemente completi.
