# Analisi Produzione · accesso online

Pagina di accesso (GitHub Pages) alle due versioni dell'app **Analisi Produzione**:

- **Master** (azienda) e **Agenti**: si entra con email e password abilitate dal master nel pannello *Gestione utenti*.
  Al primo accesso ogni utente deve cambiare la password.
- Le due app sono pubblicate **cifrate** in `app/master.bin` e `app/agenti.bin`: senza login il contenuto non è leggibile.
  La chiave si riceve da Supabase (progetto `analisi-vendite`, tabella `app_chiavi`) solo dagli utenti abilitati
  alla versione giusta (un agente non può aprire la versione master).
- I file caricati nell'app (tabulati, fatture, statini) restano nel browser di chi li carica: non vengono inviati online.
- Utenti in Supabase: tabella `utenti` + funzione `utenti` (crea, password, attiva/disattiva, versione, elimina).
- `keepalive`: un'azione programmata contatta Supabase ogni 2 giorni perché il piano gratuito non vada in pausa.
