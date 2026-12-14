# Dentro il guscio – Project Work PW 17

**Università Telematica Pegaso** · Corso di laurea L-31 Informatica per le Aziende Digitali
Tema 3 – Tecnologia web per la sostenibilità d'impresa · Traccia 17
Studente: Carmine Rea · Matricola: 0312300987 · A.A. 2025/2026

## Il progetto

Pagina web statica che presenta e commenta il **Bilancio di Sostenibilità 2024 di Gruppo Eurovo**, azienda del settore primario attiva lungo tutta la filiera delle uova: mangimi, allevamento, selezione, ovoprodotti e logistica.

La pagina segue il percorso dell'uovo e affronta i temi principali del report: metodologia e materialità, benessere animale, ambiente, persone, valore economico. Chiude con una valutazione critica ("luci e ombre"), gli obiettivi dichiarati e il download dei documenti originali.

Pagina online: https://carminerea9926.github.io/pw17-eurovo-sostenibilita/

## Struttura

```
├── index.html        pagina principale (HTML5 semantico, commentato)
├── css/
│   └── stile.css     foglio di stile (CSS3, commentato per sezioni)
├── report/
│   ├── Eurovo_Bilancio_Sostenibilita_2024.pdf
│   └── Eurovo_Relazione_Impatto_2024.pdf
└── README.md
```

## Scelte tecniche

- Solo **HTML5 e CSS3**, senza JavaScript né framework.
- Illustrazioni e grafici a barre realizzati **interamente in CSS**: non ci sono immagini esterne.
- Layout responsive con **CSS Grid**, **Flexbox** e media query.
- Accessibilità: link "salta al contenuto", tag semantici, `aria-labelledby`, tabelle con `caption` e `scope`, descrizioni testuali dei grafici, rispetto di `prefers-reduced-motion`.
- Approfondimenti apribili con `<details>`/`<summary>`.

## Fonti

- Gruppo Eurovo, *Bilancio di Sostenibilità 2024* (4ª edizione, GRI Standards).
- Eurovo S.r.l. Società Benefit, *Relazione d'Impatto 2024*.

Progetto a scopo didattico, non affiliato a Gruppo Eurovo.
