# Pallone virtuale

![Pallone virtuale](logo.png)

Web app per tenere traccia delle partite di **eFootball** tra Andrea e Federico: scegli le squadre (con i nomi reali anche per quelle senza licenza), inserisci il risultato e, se finisce in pareggio, i rigori. Classifica, testa a testa, record, squadre e paesi più usati con mappa del mondo.

## Come usarla sul telefono

1. Apri l'indirizzo GitHub Pages della repository con **Safari** sull'iPhone.
2. Tocca **Condividi** e poi **Aggiungi alla schermata Home**.
3. L'app si apre a schermo intero con l'icona di Pallone virtuale.

## Dove finiscono i dati

Le partite restano **solo nel browser del telefono** (localStorage). Al primo avvio l'app contiene già le 50 partite dello storico.

- Usa **Impostazioni → Scarica backup** ogni tanto: se cancelli i dati di Safari o cambi telefono, lo reimporti con **Importa backup**.
- La versione installata sulla Home e quella aperta in Safari hanno dati separati: inserisci le partite sempre dalla stessa.

## Sezioni

- **Nuova partita**: versione del gioco (eFootball 2026 o 2027), giocatori, squadre, risultato, rigori.
- **Classifica**: testa a testa, punti, vittorie, pareggi, sconfitte, gol, rigori, forma, record.
- **Partite**: storico con ricerca ed eliminazione.
- **Squadre usate** e **Paesi**: classifiche d'uso, con la mappa del mondo.
- **Database**: circa 720 squadre e nazionali con nome reale e nome in gioco.
- **Impostazioni**: nomi dei giocatori, punti per i rigori, backup.

## File

- `index.html`: l'app
- `teams.js`: database squadre (fonte nomi in gioco: footylogos.com)
- `seed.js`: le 50 partite importate al primo avvio
- `world.json`: mappa del mondo (world-atlas, Natural Earth)
- icone e `manifest.webmanifest` per la schermata Home
