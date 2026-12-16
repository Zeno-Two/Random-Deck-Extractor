# Random Deck Extractor

Una modesta applicazione web locale per estrarre deck casuali di Yu-Gi-Oh! suddivisi per serie.

## Funzionalità

- **Selezione per serie:** scegli tra Yu-Gi-Oh!, GX, 5D’s, ZEXAL, ARC-V e VRAINS.
- **Estrazione casuale:** estrae un deck tra quelli ancora disponibili nella categoria selezionata.
- **Lista delle carte:** mostra separatamente Main Deck ed Extra Deck, con il numero di copie per carta.
- **Dettagli delle carte:** seleziona il nome di una carta per visualizzarne tipo, statistiche, effetto e artwork. Descrizioni e immagini sono fornite da [YGOPRODeck](https://ygoprodeck.com/) e richiedono una connessione Internet.
- **Copia negli appunti:** copia la decklist in formato compatibile con i file `.ydk`.
- **Deck già copiati:** un deck diventa non disponibile solo dopo che la copia negli appunti è riuscita. L’estrazione da sola non lo segna come usato.
- **Contatore per categoria:** indica quanti deck sono ancora disponibili nella serie selezionata.
- **Ripristino per categoria:** rende nuovamente disponibili i deck copiati della sola categoria selezionata.
- **Salvataggio nel browser:** lo stato dei deck copiati è conservato in `localStorage` sul dispositivo e nel browser utilizzato.

## Come usarlo

1. Scarica o clona il progetto.
2. Apri `EstraiDeck.html` con un browser moderno.
3. Seleziona una serie e premi **Estrai un deck casuale**.
4. Seleziona una carta per aprirne i dettagli, oppure premi **Copia il deck negli appunti** per copiare la lista.
5. Per rendere nuovamente disponibili i deck copiati, premi **Ripristina i deck di questa categoria**.

Non è necessario installare dipendenze o avviare un server. Per visualizzare descrizioni e immagini delle carte è necessaria una connessione Internet.

## Struttura del progetto

- `EstraiDeck.html` — applicazione web e dati utilizzati per mostrare ed estrarre i deck.
- `index.csv` — indice dei deck con serie, personaggio, titolo e conteggi delle carte.
- `YuGiOh/`, `GX/`, `5DS/`, `ZEXAL/`, `ARCV/`, `VRAINS/` — decklist in formato `.ydk`, organizzate per serie.

## Note

- I deck copiati vengono registrati separatamente per browser e dispositivo; cancellare i dati del browser o usare un altro browser azzera questo stato locale.
- Le informazioni esterne sulle carte possono non essere disponibili se YGOPRODeck o la connessione Internet non sono raggiungibili. L’estrazione e la visualizzazione delle decklist restano disponibili.
- I mazzi anche all'interno della stessa categoria presentano power level diversi sulla base dei supporti usciti negli anni successivi.
- L'appartenenza a una serie non presuppone la presenza di carte di solo quella serie; il criterio per la decisione è la data di uscita dell'archetipo a cui poi possono essere aggiunti supporti postumi che sinergizzano.
