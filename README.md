# Diario Allenamenti

App web per la palestra, installabile su Android e utilizzabile senza internet.

- Importa la scheda EvolutionFit (file .mhtml scaricato da Chrome, oppure .html + immagini).
- Più schede salvate insieme, con la tendina «Scheda attiva». Oltre a EvolutionFit legge anche schede in un file .json dell'app.
- Registra peso e ripetizioni di ogni serie.
- Timer di recupero a schermo intero con suono e vibrazione.
- Storico, grafici e record personali.
- I dati restano sul telefono; backup in un file da salvare su Google Drive.

Sito: https://pierpaolomarchica-lang.github.io/allenamenti/

## Libreria esercizi
Le immagini in `lib/` vengono da [Free Exercise DB](https://github.com/yuhonas/free-exercise-db), rilasciato con licenza Unlicense (pubblico dominio). Nomi italiani e muscoli allenati sono stati scritti per questa app.

## Reel
Sezione «Reel»: link (Instagram, TikTok, YouTube) con titolo e nota, divisi per gruppo muscolare, Cardio e Stretching. Un reel compare su tutti gli esercizi di quel gruppo (scheda e libreria) oppure su un esercizio preciso. Per i preferiti si può salvare un video corto sul telefono (IndexedDB), visibile offline. I video non entrano nel backup: solo link e note.

## Muscoli illustrati
Ogni esercizio mostra il muscolo allenato in rosso pieno e i complementari in tinte via via più chiare. In `lib/m/` ogni inquadratura ha due file: `<vista>.webp` (disegno) e `<vista>-z.webp` (mappa dei muscoli, usata per colorare).

Le immagini in `lib/m/` sono distribuite con licenza [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.it) e derivano da [Écorché](https://github.com/Charleeh/ecorche) (CC BY-SA 4.0), basato su [BodyParts3D](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/), © The Database Center for Life Science (CC BY 4.0), e [Z-Anatomy](https://www.z-anatomy.com/) di Gauthier Kervyn (CC BY-SA 4.0). Modifiche: inquadrature 2D, colori, nomi italiani, alcuni muscoli nascosti per mostrare quelli profondi.
