# Presentation Director — Claude Skill

Skill specializzata nel guidare un agente AI nella creazione di presentazioni di alto livello.

## Cosa fa

La skill **non crea il file finale** della presentazione (salvo istruzione esplicita). Produce invece:

- ricerca e riferimenti visuali (Pinterest, Awwwards, Deck.gallery, Dribbble, Behance, Typewolf, Mobbin, ecc.)
- direzione creativa (mood, palette, tipografia, trattamento immagini, layout)
- struttura narrativa adattata al tipo (pitch, sales, keynote, scolastica, report, portfolio, ecc.)
- storyboard slide-by-slide
- prompt visuali per immagini/mockup
- speaker notes
- checklist qualità

L'agente userà poi il miglior tool disponibile per costruire il file finale: PowerPoint, Keynote, Google Slides, Canva, Figma, Gamma, Beautiful.ai, Tome, HTML, React, python-pptx, ecc.

## Obiettivo

Presentazioni belle, curate, professionali, premium, persuasive — **non generiche**. Lontane dall'effetto "template stock" e dall'effetto "documento Word trasformato in slide".

## Installazione

### Claude Code / Claude Desktop
Copia la cartella `presentation-director/` nella tua directory skills locale, oppure clona il repo:

```bash
git clone https://github.com/Retr01050/presentation-director.git
```

Poi punta la tua configurazione di Claude alla cartella che contiene `SKILL.md`.

### Altri agenti AI
Apri `SKILL.md` e usalo come system prompt o come riferimento per il tuo agente. Il contenuto è auto-sufficiente e indipendente dal tool.

## Quando si attiva

Ogni volta che l'utente chiede di creare, progettare, strutturare o migliorare:
- presentazioni, slide, pitch deck, investor deck, sales deck
- keynote, talk, conferenze
- portfolio, case study, report
- proposte commerciali, brand deck, strategy deck
- presentazioni scolastiche o di prodotto

…anche senza usare la parola esatta "presentazione".

## Licenza

MIT — usala, modificala, ridistribuiscila.
