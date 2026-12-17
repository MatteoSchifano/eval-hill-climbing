# eval-hill-climbing

una skill per [claude code](https://claude.com/claude-code) che aiuta a costruire un eval e a migliorarne il punteggio con l'hill climbing (prompt, modello, costo, velocità) senza peggiorare il risultato vero.

ispirata dal video di anthropic sugli eval: un eval è solo un proxy della produzione, e il lavoro vero è tenerlo vicino alla realtà mentre lo si scala.

## cosa contiene

- il giro di hill climbing: leggi i fallimenti, cambia una cosa sola, rimisura, tieni o annulla, annota.
- le cinque correzioni prima di salire:
  1. criteri chiari e verificabili (niente «completa e utile»);
  2. input veri presi dalla produzione, non inventati;
  3. rumore misurato su 3-5 giri uguali;
  4. train/test fisso contro l'overfitting;
  5. un solo obiettivo, pavimenti per tutto il resto.
- il controllo finale: rileggere a mano le risposte che contano prima di dichiarare vittoria.

## installazione

copia la cartella `eval-hill-climbing/` in una di queste:

- `~/.claude/skills/` per averla in tutti i progetti;
- `.claude/skills/` dentro un progetto per averla solo lì.

```bash
git clone https://github.com/MatteoSchifano/eval-hill-climbing.git
mkdir -p ~/.claude/skills
cp -r eval-hill-climbing/eval-hill-climbing ~/.claude/skills/
```

claude code la carica da solo quando il compito parla di eval, punteggi, prompt da migliorare o confronti fra modelli. si può anche caricare su claude.ai come skill personale.

## licenza

mit, vedi [LICENSE](LICENSE).
