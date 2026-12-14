# Pounce!

![Version](https://img.shields.io/badge/version-1.0-blue.svg)
![License](https://img.shields.io/badge/license-GPLv3-green.svg)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20Tablet-lightgrey.svg)
![Dependencies](https://img.shields.io/badge/dependencies-none-success.svg)

Un gioco interattivo a file singolo progettato specificamente per l'istinto predatorio, la percezione visiva e il divertimento dei gatti.

## Idea di Base

Molti giochi digitali per animali risultano sovraccarichi di stimoli, frenetici o poco leggibili per la vista felina. **Pounce!** nasce dall'idea di ricreare un piccolo ecosistema luminoso e minimalista, calibrato sull'etologia del gatto:

- **Spettro Visivo Felino**: I gatti percepiscono principalmente le tonalita del blu, del ciano e del giallo/oro, con una spiccata sensibilita al contrasto e al movimento rapido. Il gioco utilizza uno sfondo nero puro (`#000000`) su cui risaltano esclusivamente elementi ad alta luminanza.
- **Scarsita Controllata e Agguato**: Invece di affollare lo schermo, il gioco privilegia la comparsa di una singola preda alla volta alternata a brevi pause di attesa, stimolando la concentrazione, il puntamento e lo scatto improvviso.
- **Atmosfera Delicata**: Nessun suono aggressivo o effetto stroboscopico violento. Ogni cattura dissolve la preda in una nube morbida di particelle luminose accompagnata da melodie cristalline.

## Spiegazione del Gioco

**Pounce!** e realizzato in un unico file HTML auto-contenuto, pronto per essere avviato su qualsiasi tablet o schermo touch senza installazioni.

### Le Prede Luminose
Sullo schermo compaiono diverse tipologie di bersagli, ognuna con un comportamento motorio dedicato (pause improvvise, scatti rapidi, traiettorie curve o fluttuanti):
- **Luci Fatate**: Sfere luminose che pulsano ed emettono raggi flare stellati.
- **Topini Luminosi**: Sagome stilizzate ad alto contrasto dotate di codina sinuosa.
- **Farfalle**: Creature con battito d'ali continuo e volo irregolare.
- **Libellule**: Elementi rapidi con ali traslucide iridescenti.
- **Piume**: Oggetti leggeri che fluttuano lentamente nello spazio.

### Interazione Multi-Touch e Audio Procedurale
- **Rilevamento Multi-Zampa**: Supporta tocchi multipli simultanei e strisciamenti sullo schermo. Al contatto, la preda si dissolve in una nube di polvere luminosa e onde concentriche.
- **Sintesi Sonora (Web Audio API)**: Il motore audio genera in tempo reale richiami naturali a bassa intensita (leggeri squittii, fruscii d'ali e campanellini acuti) e brevi arpeggi pentatonici al momento della cattura.

### Controlli a Prova di Zampa
Per evitare che il gatto esca accidentalmente dal gioco o apra menu indesiderati, l'accesso alle impostazioni e protetto da un pulsante discreto nell'angolo in alto a destra che si attiva **solo mantenendo la pressione per 2 secondi consecutivi**. Dal pannello di controllo e possibile:
- Visualizzare il contatore delle catture.
- Filtrare le tipologie di prede attive.
- Regolare il ritmo di gioco scegliendo tra **1 Preda (Agguato)**, **2 Prede (Gioco)** o **3 Prede (Frenesia)**.
- Regolare il volume, disattivare l'audio o attivare la modalita a schermo intero.

## Licenza

Questo progetto e distribuito sotto licenza **GNU General Public License v3.0 (GPL-3.0)**. E possibile ridistribuire e/o modificare il software secondo i termini della licenza GNU GPL pubblicata dalla Free Software Foundation, nella versione 3 o successive.

---

Officina degli Enigmi
Copyright © 2026 by Alessandro Valli