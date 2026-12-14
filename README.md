# Pounce!

![Version](https://img.shields.io/badge/version-1.0-38bdf8?style=flat-square)
![License](https://img.shields.io/badge/license-GPL--3.0-fbbf24?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-ready-22c55e?style=flat-square)
![Offline](https://img.shields.io/badge/offline-supported-0ea5e9?style=flat-square)

Un gioco interattivo progettato specificamente per l'istinto predatorio, la percezione visiva e il divertimento dei gatti. Realizzato come Progressive Web App (PWA) installabile su tablet e dispositivi touch, utilizzabile anche completamente offline.

## Idea di Base

Molti giochi digitali per animali risultano sovraccarichi di stimoli, frenetici o poco leggibili per la vista felina. **Pounce!** nasce dall'idea di ricreare un piccolo ecosistema luminoso e minimalista, calibrato sull'etologia del gatto:

* **Spettro Visivo Felino**: I gatti percepiscono principalmente le tonalità del blu, del ciano e del giallo/oro, con una spiccata sensibilità al contrasto e al movimento rapido. Il gioco utilizza uno sfondo nero puro (`#000000`) su cui risaltano esclusivamente elementi ad alta luminanza.

* **Scarsità Controllata e Agguato**: Invece di affollare lo schermo, il gioco privilegia la comparsa di una singola preda alla volta in posizioni casuali dello schermo, alternata a brevi pause di attesa, stimolando la concentrazione, il puntamento e lo scatto improvviso.

* **Atmosfera Delicata**: Nessun suono aggressivo o effetto stroboscopico violento. Ogni cattura dissolve la preda in una nube morbida di particelle luminose accompagnata da melodie cristalline.

## Spiegazione del Gioco

**Pounce!** è sviluppato con tecnologie web standard e può essere avviato direttamente nel browser oppure installato nella schermata principale del tablet come app nativa a schermo intero.

### Le Prede Luminose

Sullo schermo si materializzano diverse tipologie di bersagli in punti casuali dell'area di gioco, ognuna con un comportamento motorio e un richiamo sonoro dedicato:

* **Luci Fatate**: Sfere luminose che pulsano, emettono raggi flare stellati e producono un bagliore sonoro cristallino.

* **Topini Luminosi**: Sagome stilizzate ad alto contrasto dotate di codina sinuosa, movimento rapido e brevi squittii acuti.

* **Farfalle**: Creature con battito d'ali continuo, volo irregolare e un morbido sfarfallio acustico.

* **Libellule**: Elementi rapidi con ali oscillanti ad alta frequenza e un ronzio sottile.

* **Piume**: Oggetti leggeri che fluttuano lentamente nell'aria accompagnati da un lieve fruscio discendente.

### Interazione Multi-Touch e Sistema Audio

* **Rilevamento Multi-Zampa**: Supporta tocchi multipli simultanei e strisciamenti sullo schermo. Al contatto, la preda si dissolve in una nube di polvere luminosa.

* **Sintesi Sonora Procedurale (Web Audio API)**: Il motore audio genera in tempo reale sia i richiami dedicati di ciascuna delle cinque prede sia brevi arpeggi pentatonici cristallini al momento della cattura, senza dipendere da file esterni.

### Controlli a Prova di Zampa e Gestione Schermo

Per evitare che il gatto esca accidentalmente dal gioco o apra menu indesiderati, l'accesso alle impostazioni è protetto da un pulsante discreto nell'angolo in alto a destra che si attiva **solo mantenendo la pressione per 2 secondi consecutivi**. Dal pannello di controllo è possibile:

* Visualizzare e azzerare il contatore delle catture.

* Scegliere il ritmo di gioco tra **1 Preda (Agguato)**, **2 Prede (Gioco)** o **3 Prede (Frenesia)**.

* Attivare o disattivare singolarmente ciascuna delle cinque tipologie di prede.

* Attivare o disattivare gli **Effetti sonori**.

* Mantenere lo schermo attivo durante l'intera sessione di gioco tramite l'opzione **Mantieni schermo acceso**, basata sulla **Screen Wake Lock API** (con meccanismo automatico di continuità su browser che non la supportano).

* Attivare o uscire dalla modalità a schermo intero.

## Installazione e Struttura dei File

Per distribuire o ospitare **Pounce!** come PWA, collocare nella stessa directory i seguenti file:

* `index.html`: Applicazione completa con motore grafico, audio procedurale e gestione PWA.

* `manifest.json`: Configurazione per l'installazione a schermo intero.

* `sw.js`: Service Worker per il salvataggio in cache e l'utilizzo offline.

* `icon-192.png` e `icon-512.png`: Icone dell'applicazione.

## Licenza

Questo progetto è distribuito sotto licenza **GNU General Public License v3.0 (GPL-3.0)**. È possibile ridistribuire e/o modificare il software secondo i termini della licenza GNU GPL pubblicata dalla Free Software Foundation, nella versione 3 o successive.

Officina degli Enigmi
Copyright © 2026 by Alessandro Valli