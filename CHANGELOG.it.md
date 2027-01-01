# Changelog

[English](CHANGELOG.md) | **Italiano**

Tutte le versioni di acrk-tray, dalla più recente. Le versioni seguono `MAJOR.MINOR.PATCH`;
il setup di ognuna è nella pagina [Releases](https://github.com/agastal/acrkchallenge-Release/releases).

## [0.24.0] - 2027-01-01

Correzioni per il Real Rally, gli stage della community a un clic prima del rally, e le risposte dell'organizzatore
ai tuoi dati per l'assistenza.

### Novità

- **Risposte dell'assistenza** nel menu apre la pagina Assistenza del sito, dove l'organizzatore risponde ai dati
  che hai inviato; dopo l'invio, un clic sul messaggio apre direttamente la tua risposta.
- **Meno immagini inviate**: una prova che vale solo per il time attack parte senza screenshot. Vanno solo con le prove
  che possono contare in una sfida, e con quelle che il gioco non ha salvato.
- Una sfida su uno stage della community che non hai lo dice nella finestra Sfide, e non lascia avviare un tentativo
  che andrebbe perso.
- Togliendo una località in «Stage della community», l'app avvisa se serve a un Real Rally che devi ancora correre.
- Quando un Real Rally annunciato si corre su **stage della community** che non hai, l'app te lo dice appena è
  pubblicato, con il giorno di apertura: un clic sul messaggio apre la finestra con la località già spuntata.

### Correzioni

- Real Rally: tornare al menu principale a metà prova e rifarla ora ritira la prova, come vuole il regolamento:
  ogni prova al primo colpo. Prima il tentativo abbandonato non veniva contato.
- Un'altra lista di stage costruita con gli stessi strumenti degli stage della community, ma non nostra, ora viene
  riconosciuta: gli stage della community non vengono installati sopra e l'app te lo segnala (prima i nostri stage
  potevano sparire dal gioco).
- Real Rally: uno stage di un altro mod guidato in un Rally Weekend non fa più arrivare le prove del rally come
  semplice time attack, né blocca «Prepara il rally».
- Un Real Rally pubblicato ma non ancora aperto non viene più scritto nel gioco prima dell'apertura: le prove
  guidate in anticipo non avrebbero contato.
- «Stage della community» non sfarfalla più durante lo scarico.
- Circuiti a giri (Livigno): al sito arriva il tuo giro migliore. Prima arrivava l'ultimo.

## [0.23.0] - 2026-12-08

Il tuo profilo di pilota sul sito: statistiche, chilometri e un grado che cresce guidando.

### Novità

- **Il mio profilo** nel menu apre il tuo profilo sul sito: vittorie, record, chilometri guidati e il tuo grado. Lo
  vedi solo tu, finché non scegli diversamente.
- **Profilo pubblico sul sito** nelle Impostazioni, spento per default: spuntalo e chiunque può aprire il tuo profilo,
  e il tuo nome nelle classifiche porta lì con il badge del grado. Puoi toglierlo quando vuoi.
- Un messaggio quando raggiungi un nuovo grado (Novizio, Amatore, Esperto, Professionista, Campione, Leggenda), con i
  chilometri guidati.

### Correzioni

- Un altro elenco di stage messo in una sottocartella di Paks o ~mods del gioco ora viene visto: gli stage della
  community non si installano sopra e l'app ti dice di spostarlo fuori dalla cartella del gioco (prima gli stage
  potevano sparire dal gioco o mandarlo in crash al caricamento).

## [0.22.0] - 2026-11-28

Per il Rallye Sanremo: gli stage della community ora sono divisi per località, Sardegna e Sanremo, e scegli tu quali
avere nel gioco.

### Novità

- **Stage della community...** mostra una scheda per località (Sardegna, Sanremo) con i suoi stage, i chilometri, il
  fondo e quanto pesa. Spunta le località che vuoi e premi **Applica**: l'app scarica quello che manca e toglie quelle
  senza spunta, così puoi tenere solo la località del Real Rally della settimana e risparmiare spazio.
- Quando esce una release nuova degli stage, tutte le località partono spuntate; togli la spunta a quelle che non vuoi
  prima di **Applica**.
- Se un Real Rally si corre su una località che non hai nel gioco, l'app ti dice quale spuntare.

## [0.21.3] - 2026-11-22

Per il Rally di Svezia: i Real Rally sulle prove svedesi del gioco si preparano come gli altri.

### Correzioni

- **Real Rally**: un rally sulle prove svedesi della 0.7 del gioco viene scritto nel gioco; prima l'app lo rifiutava.
- **Real Rally**: il rally si prepara anche dopo aver creato una lobby **Weekend di rally** nel multigiocatore del
  gioco (Multigiocatore › Crea lobby); dall'aggiornamento del gioco del 19 novembre una lobby così fermava l'app,
  che diceva che nel gioco non c'era un Rally Weekend.

## [0.21.2] - 2026-11-19

Per l'aggiornamento 0.7 del gioco: gli stage della community si fanno da parte prima che il gioco si apra, così si vedono i nuovi stage svedesi.

### Correzioni

- Dopo un aggiornamento del gioco su Steam gli stage della community si spengono prima che apri il gioco, anche
  quando l'aggiornamento finisce con l'app già aperta; prima gli stage nuovi del gioco (quelli svedesi della 0.7)
  restavano nascosti finché il gioco non veniva chiuso una volta.
- Un record con una penalità arriva al sito con il suo meteo; prima aspettava il controllo dell'organizzatore.
- Gli stage della community non vengono installati, e un Real Rally su di essi non viene preparato, se un'altra
  lista di stage nella cartella del gioco li nasconderebbe (come un pacchetto WRC Generations): l'app dice quale file.

### Modifiche

- **Invia dati per l'assistenza...** dice anche dove è installato il gioco, la sua versione e gli stage della
  community file per file.

## [0.21.1] - 2026-11-15

### Correzioni

- **Real Rally**: la registrazione dei tempi parte già alla prima tappa dopo **START RALLY**; con la 0.21.0
  partiva solo dalla seconda.

## [0.21.0] - 2026-11-15

Gli stage nostri nel gioco: l'app installa quelli sardi, e il Real Rally registra solo le sue prove.

### Novità

- **Stage della community...** nel menu: installa nel gioco gli stage costruiti dall'organizzatore su strade
  vere (Sardegna: Monte Lerno, Argentiera, Aggius e Capo Caccia, in entrambi i sensi), a gioco chiuso, e li
  toglie con **Disinstalla**. Lo scarico riprende da dove si era fermato; ogni file è controllato prima di
  entrare nel gioco.
- Dopo un aggiornamento del gioco su Steam l'app spegne gli stage finché non escono quelli per la nuova
  versione, e avvisa quando ce ne sono di nuovi. Un Real Rally su stage non installati non viene preparato:
  l'app te lo dice.
- La disinstallazione di acrk-tray propone di togliere anche gli stage.

### Modifiche

- **Real Rally**: la registrazione dei tempi non parte più all'apertura del gioco, ma quando premi
  **START RALLY** o carichi una prova del rally con il Rally Weekend in corso (come quando lo riprendi dal
  parco assistenza). Le prove in altre modalità non vengono più registrate e non possono contare contro il
  rally. Fermata a mano, riparte alla prossima prova del rally.

### Correzioni

- Un respawn (l'auto rimessa in strada) non viene più preso per un riavvio: non ritira più una prova del
  Real Rally né un tentativo di una sfida.
- **Migliore di N**: guidare di nuovo la prova dalla schermata dei risultati, senza armare, ora prende il
  tentativo successivo; prima quella prova andava solo al time attack.
- Un riavvio o il ritorno al menu tra un arrivo e il suo risultato non ritira più il tentativo concluso.
- **Prepara il rally** funziona su un salvataggio il cui Rally Weekend non è stato aperto dall'aggiornamento
  del gioco del 6 ottobre.

## [0.20.0] - 2026-11-08

Il Real Rally: l'app lo prepara da sola, e ogni prova conta al primo colpo.

### Novità

- **Il Real Rally aperto si prepara da solo**: con *Prepara da sola il Real Rally aperto, a gioco chiuso*
  in **Impostazioni** (attiva di serie) l'app lo scrive nel Rally Weekend del gioco all'avvio, quando
  chiudi il gioco e ogni 30 minuti, e un fumetto dice quando è pronto. Con un Real Rally nel gioco la
  registrazione dei tempi parte all'apertura del gioco. **Prepara il rally** in **Sfide...** funziona
  ancora a mano.
- Un Real Rally già chiuso ancora in corso nel gioco viene sostituito da quello aperto, e il fumetto lo
  dice; un Rally Weekend tuo in corso non viene mai toccato: un fumetto ti chiede di finirlo o di ritirarti.
- **Ogni prova al primo colpo**: un riavvio dal menu di pausa, o il gioco chiuso a metà prova o prima che
  il risultato sia salvato, ritira la prova (*riavvio a metà prova*).
- Le **condizioni del tracciato** scelte dall'organizzatore (strada bagnata, neve, aderenza) vengono
  scritte nel Rally Weekend e controllate: cambiate nel menu, la prova non conta.
- Un Real Rally può avere prove in più località.

### Modifiche

- I rally del sito nell'app si chiamano **Real Rally**.
- Una prova di un Real Rally viene mandata senza foto: meteo, ora, condizioni del tracciato e regole
  vengono letti dal salvataggio del gioco e controllati dal sito.

### Correzioni

- Un salvataggio con una prova aggiunta da una mod (Sando Rally, ACR Extra Stages) non impedisce più
  di preparare il rally.

## [0.19.1] - 2026-11-06

Un avviso più chiaro mentre una prova aspetta l'organizzatore.

### Modifiche

- In **Sfide...** un tentativo la cui prova il gioco non ha salvato, e che aspetta il controllo
  dell'organizzatore, ora dice **In attesa di convalida** invece di **In corso**: non c'è niente da fare se
  non aspettare, riavviare l'app o il PC non cambia nulla.

## [0.19.0] - 2026-11-01

I rally sul Rally Weekend del gioco, a partire da un test provvisorio, e un avviso più chiaro quando
una prova arriva dopo la chiusura della sua sfida.

### Novità

- I **rally** del sito si corrono nel **Rally Weekend** del gioco: nella finestra **Sfide** un rally ha una
  scheda sua (viola, **TEST WE RALLY** per il test) con lo stato di ogni prova, e il pulsante
  **Prepara il rally**. A gioco chiuso scrive il rally (prove, meteo e ora di ognuna, auto, regole di gara)
  nel Rally Weekend del gioco, dopo aver tenuto una copia del salvataggio, e avvia la registrazione dei
  tempi. I risultati di prove libere e time attack non vengono toccati. Poi nel gioco: Racing > Rally >
  Rally Weekend > START RALLY.
- Dopo ogni prova del rally un avviso dice se conta, o perché no (meteo, ora, auto o regole di gara
  cambiati nel menu). I riavvii sono permessi: conta il primo risultato di ogni prova.
- Una prova su una sfida chiusa da pochi giorni mostra **Sfida chiusa** con il giorno e l'ora della
  chiusura, e l'overlay sul gioco dice *solo time attack · sfida chiusa* (o *· nessun tentativo armato*).

## [0.18.1] - 2026-10-31

Una correzione per i tentativi avviati con una prova già in corso.

### Correzioni

- **Avvia il mio tentativo** premuto con una prova già in corso (per esempio dal menu di pausa
  del gioco) non brucia più il tentativo quando ricominci la prova: una prova che l'app trova già
  iniziata non conta mai, e il tentativo parte con la prova successiva dalla linea di partenza.

## [0.18.0] - 2026-10-28

Weekly e multistage riconoscibili a colpo d'occhio, e il meteo delle prove del Rally Weekend
noto senza aspettare l'organizzatore.

### Novità

- La finestra **Sfide** dice a che tipo di evento appartiene ogni prova: **WEEKLY** in giallo
  o **MULTI-STAGE** in arancione, prima del nome dell'evento. Anche l'elenco del pannello pilota
  lo indica.
- Una prova guidata nel **Rally Weekend** del gioco arriva al sito con il suo meteo e la sua ora
  (notte compresa), anche quando non è il tuo miglior tempo su quella prova e quell'auto: niente
  più attesa che l'organizzatore controlli il meteo dalla foto.

## [0.17.0] - 2026-10-25

Un benvenuto per i nuovi piloti, e le immagini inviate con ogni prova corrette sugli schermi
con il ridimensionamento di Windows.

### Novità

- Quando il collegamento al sito è approvato, l'app apre nel browser una pagina di benvenuto
  con il tuo nome: come funzionano il time attack e le sfide, come chiedere aiuto, la guida e il
  Discord. Con il gioco aperto aspetta: un clic sulla notifica **Collegato** la apre.

### Correzioni

- Con il ridimensionamento dello schermo di Windows sopra il 100% (125%, 150%, 200%...), le
  immagini inviate con ogni prova mostravano solo l'angolo in alto a sinistra dello schermo.
  Ora mostrano tutta la finestra del gioco.

## [0.16.0] - 2026-10-24

Il primo passo verso la sfida ai tempi degli altri piloti: ogni prova conclusa arriva al sito
con la sua traccia.

### Novità

- Con ogni prova conclusa l'app invia la sua traccia: la distanza percorsa circa quattro volte
  al secondo, dal via all'arrivo (nessuna posizione sulla mappa, niente sterzo, acceleratore o
  freno). Il sito la conserva solo per il tuo miglior tempo su ogni prova, auto e condizioni.
  Servirà a una prossima versione per mostrare durante la guida il distacco dal tempo di un altro
  pilota. Per ora non cambia niente in quello che vedi.

## [0.15.0] - 2026-10-23

Un avviso più affidabile quando la prova nel gioco non è quella della sfida, una nuova icona e
uno spazio per descrivere il problema quando invii i dati per l'assistenza.

### Novità

- «Invia dati per l'assistenza...» apre una finestra con uno spazio dove descrivere il problema
  (facoltativo, fino a 1000 caratteri): l'organizzatore lo legge insieme ai dati.
- Una nuova icona nell'area di notifica: grigia a riposo, ambra mentre aspetta il gioco, rossa
  mentre registra i tuoi tempi.

### Correzioni

- L'avviso «Controlla la prova» ora compare anche per le prove che il gioco mostra con un nome
  corto (come «Galles Cwmbiga»), che prima sfuggivano, e anche quando avvii il tentativo con la
  prova già caricata. Lo mostra anche l'overlay sul gioco. Torna al menu prima della partenza,
  altrimenti il tentativo viene ritirato.

## [0.14.0] - 2026-10-11

La nebbia ora è un meteo a sé.

### Novità

- Due nuove condizioni, *nebbia* e *notte, nebbia*: una prova con nebbia leggera o fitta non conta
  più come asciutto. Il pannello pilota e la finestra Sfide le mostrano con il loro nome, e il
  distacco dal record confronta una prova nella nebbia solo con le tue prove nella nebbia.

## [0.13.1] - 2026-10-08

Un doppio clic sull'icona non ferma più la registrazione appena avviata.

### Correzioni

- Un doppio clic sull'icona nell'area di notifica avviava la registrazione e la fermava subito, e le
  prove guidate dopo non venivano registrate. Ora un secondo clic entro un secondo dal primo viene
  ignorato: un clic avvia la registrazione, il successivo (più tardi) la ferma.
- I dati inviati per l'assistenza ora dicono cosa ha fermato ogni registrazione (l'icona, il menu,
  una scorciatoia, il pannello pilota, la chiusura del gioco, la fine di un tentativo), così
  l'organizzatore trova prima la causa.

## [0.13.0] - 2026-10-05

Un tempo che il gioco non salva non va più perso: arriva al sito e aspetta l'organizzatore.

### Novità

- Ogni tanto il gioco finisce una prova senza salvarne il tempo. Ora l'app lo invia comunque, col tempo del
  suo cronometro e le foto della strada: compare «Prova in attesa di convalida», l'overlay dice «inviata ·
  in attesa di convalida» e l'organizzatore controlla prova, auto, meteo e penalità prima che conti. Il
  tentativo di una sfida lo aspetta invece di andare perso, e la registrazione avviata per il tentativo si
  ferma da sola come dopo ogni altro arrivo.
- Con ogni tempo l'app invia anche i nomi di prova e auto che il gioco mostra, così il sito li riconosce
  quando arriva un tempo che il gioco non ha salvato.

### Modifiche

- Le foto della strada alla partenza e dopo l'arrivo sono più nitide (grandi come la schermata della
  sessione): pioggia e neve sulla strada si giudicano meglio.
- Su uno schermo molto largo o su tre monitor le foto tengono solo la parte centrale, lo schermo davanti a te.
## [0.12.0] - 2026-10-03

Due piccole immagini della strada con ogni tempo, il puntatore del mouse fuori dai piedi e la registrazione
che si ferma con il gioco.

### Novità

- Con ogni tempo l'app invia ora due piccole immagini della finestra di gioco: la strada sulla linea di
  partenza, prima del via e a motore acceso, e la strada qualche secondo dopo l'arrivo, mentre rallenti
  dopo il traguardo. L'organizzatore vede quanta neve o acqua c'è sulla strada, e se è cambiata durante la
  prova.
- *Sposta il puntatore del mouse in un angolo al via della prova* nelle Impostazioni (spenta di serie):
  quando parte il cronometro il puntatore va nell'angolo in basso a destra dello schermo del gioco invece
  di restare in mezzo alla strada.

### Modifiche

- Quando la schermata della sessione del gioco non è stata vista, l'immagine inviata al suo posto è ora
  quella dopo l'arrivo, intera: mostra la strada, il meteo, l'ora del giorno e il tuo tempo. Quella sulla
  linea di partenza poteva cogliere la schermata di caricamento del gioco.
- Chiudere il gioco ora ferma anche *Avvia registrazione tempi* avviata a mano. Un tempo appena concluso
  viene comunque atteso; con un tentativo di sfida armato la registrazione resta accesa per quando riapri
  il gioco.

### Correzioni

- "Prova non salvata dal gioco" poteva comparire proprio all'arrivo di una prova che il gioco aveva salvato.
- Dopo la chiusura del gioco, "Gioco trovato" poteva ricomparire alcune volte di fila.

## [0.11.1] - 2026-10-02

I tempi fatti più volte di fila sulla stessa prova speciale tornano ad arrivare al sito.

### Correzioni

- Dopo diverse prove sulla stessa speciale senza tornare al menu, i tempi venivano rifiutati dal sito
  ("game_stage is missing") e non contavano da nessuna parte, nemmeno per il tentativo di una sfida.
  Ora l'app legge la speciale di ogni prova, per quante siano.

## [0.11.0] - 2026-10-02

Gli aggiornamenti si installano dall'app: con un clic, o da soli a gioco chiuso.

### Novità

- *Installa l'aggiornamento X.Y.Z* nel menu (era *Scarica l'aggiornamento*): l'app scarica la nuova
  versione, ne controlla la firma, la installa e si riavvia in pochi secondi, con impostazioni e
  collegamento come prima. Aspetta se il gioco è aperto, se stai registrando i tempi, se c'è un
  tentativo in corso o un tempo ancora da inviare, e lo dice.
- *Installale da sola, a gioco chiuso* nelle Impostazioni, sotto il controllo giornaliero (spenta di
  serie): l'app si aggiorna da sola appena non c'è niente in corso.
- Dopo un aggiornamento un avviso dice quale versione hai ora; un clic apre le novità.
- Ogni setup è firmato: l'app installa solo un setup fatto dall'organizzatore, mai uno rovinato o
  alterato.

### Modifiche

- Questo è l'ultimo aggiornamento da installare a mano: dalla 0.11.0 lo fa l'app.

## [0.10.0] - 2026-10-02

Un overlay sul gioco con il distacco dal tuo record, e le prove notturne distinte per meteo.

### Novità

- *Overlay sul gioco* nel menu: un piccolo riquadro trasparente sopra il gioco con quello che il suo
  HUD non mostra. Un pallino dice se i tempi vengono registrati (giallo spento, verde pronto, rosso
  durante una prova); accanto il tentativo della sfida o la condizione che chiede, il distacco dal
  tuo record con la sua tendenza, il tuo record e il tempo d'arrivo se il distacco resta quello, e
  che fine ha fatto la tua ultima prova (inviata con la posizione in classifica, in attesa di invio,
  non inviata, tentativo valido o ritirato). Compare solo con una prova caricata e il gioco sullo
  schermo, lascia passare i clic al gioco e non finisce negli screenshot né nelle registrazioni.
- *Posiziona l'overlay* (menu, oppure Ctrl+Maiusc+F8, modificabile nelle Impostazioni): trascinalo
  dove vuoi, poi doppio clic o di nuovo la scorciatoia per fissarlo. Mentre lo posizioni, il suo
  pallino avvia e ferma la registrazione tempi.
- L'overlay ti avvisa quando la prova caricata non è quella della sfida.
- *Prova non salvata dal gioco*: un avviso quando il gioco non conserva il risultato di una prova
  conclusa, così sai che quel tempo non è arrivato al sito.

### Modifiche

- La notte ora va con il meteo: *notte, asciutto*, *notte, bagnato* e *notte, neve / ghiaccio* sono
  condizioni distinte, nel pannello pilota e nella finestra Sfide come sul sito.

### Correzioni

- Un nuovo record che il gioco scriveva solo tra i suoi migliori tempi, senza un risultato a sé, non
  veniva inviato: ora arriva al sito.

## [0.9.0] - 2026-10-01

Un pannello pilota per il secondo monitor, con il distacco dal tuo record mentre guidi, e
un'immagine con ogni tempo anche quando l'app non vede la schermata della sessione.

### Novità

- *Pannello pilota...* nel menu: una finestra larga e bassa per il secondo monitor. Un pulsante
  avvia e ferma la registrazione dei tempi, o arma il tentativo della sfida che scegli nel suo
  elenco; accanto, il cronometro della prova, velocità e marcia, le barre di acceleratore e freno e
  la condizione richiesta dalla sfida. Ricorda dove lo metti e può restare sopra le altre finestre
  (Impostazioni).
- Il pannello mostra quanto sei avanti (verde) o indietro (rosso) rispetto al tuo miglior tempo
  sulla stessa prova speciale, auto e condizione, metro per metro, e all'arrivo resta sul distacco
  finale. La prima prova che finisci con il pannello aperto diventa il riferimento; ogni prova più
  veloce lo sostituisce. Queste tracce restano sul tuo PC.
- Quando guidi una prova di una sfida senza avviare il tentativo, un avviso ti dice che il tempo è
  valso solo per il time attack.

### Modifiche

- *Avvia/Ferma sessione* ora si chiama *Avvia/Ferma registrazione tempi*, per non confonderlo con
  AVVIA SESSIONE del gioco.
- Quando l'app non vede la schermata della sessione prima della prova (un'altra modalità di gioco,
  l'app aperta dentro la prova), cattura invece un'immagine della finestra di gioco sulla linea di
  partenza, prima del via, e dice all'organizzatore perché mancava.
- La schermata della sessione viene riconosciuta su più formati di schermo (16:10, ultrawide) e
  quando il gioco è dietro un'altra finestra che non lo copre, come il pannello pilota.
- *Apri la cartella delle sessioni* è uscito dal menu: il wiki dice dov'è la cartella, e *Invia dati per
  l'assistenza...* manda quello che serve.

### Correzioni

- I nomi lunghi delle scorciatoie non vengono più tagliati nelle Impostazioni.

## [0.8.1] - 2026-09-30

Una correzione per i tempi arrivati al sito senza la loro speciale.

### Correzioni

- Alcuni tempi arrivavano al sito con il nome della speciale sbagliato, e il sito non sapeva dove
  metterli: restavano in attesa dell'organizzatore e, nel frattempo, il tentativo che chiudevano
  restava *In corso* in *Sfide...*. Ora la speciale viene letta correttamente.

## [0.8.0] - 2026-09-29

Quando un tempo o un tentativo non arriva al sito, l'app può mandare all'organizzatore quello che
gli serve per capire perché.

### Novità

- *Invia dati per l'assistenza...* nel menu: dopo una conferma, l'app invia il registro delle tue
  ultime sessioni, le sue impostazioni, i tempi ancora da inviare, il salvataggio del gioco e un
  rapporto su app e Windows. Lo vede solo l'organizzatore e viene cancellato dopo 30 giorni; la
  chiave di collegamento non viene mai inviata. Una notifica ti dà un codice da comunicare
  all'organizzatore; se l'invio non riesce, il file resta sul Desktop e lo mandi tu.

## [0.7.0] - 2026-09-28

L'app può registrare da sola mentre il gioco è aperto, e nessun tentativo va perso per una
registrazione avviata nel momento sbagliato.

### Novità

- *Registra da solo quando il gioco è aperto*, nelle Impostazioni (spenta di serie): la
  registrazione parte quando apri il gioco e si ferma quando lo chiudi. Se la fermi a mano con il
  gioco aperto, aspetta che tu lo chiuda.
- Un clic sinistro sull'icona dell'app avvia o ferma la registrazione; il menu è sul clic destro.
  Con un tentativo armato o in corso il clic sinistro apre il menu, così un clic non lo ritira.

### Correzioni

- Avviare la registrazione mentre il gioco mostrava ancora il risultato della prova precedente
  consumava un tentativo di una sfida: l'app prendeva quel tempo fermo per una partenza, e la
  ripartenza che seguiva ritirava il tentativo.
- Le prove guidate dopo aver fermato e riavviato la registrazione senza uscire dalla speciale
  arrivavano al sito senza l'immagine della schermata della sessione. Ora l'app osserva quella
  schermata finché è aperta, anche quando non registra; l'immagine resta nella sua memoria finché
  non invia una prova.

## [0.6.2] - 2026-09-27

Le sessioni registrate non riempiono più il disco.

### Modifiche

- Le sessioni registrate (circa 85 MB per ora di guida) le pulisce l'app: all'inizio di ogni
  sessione cancella quelle più vecchie di 30 giorni, poi le più vecchie finché il resto sta in
  500 MB.

## [0.6.1] - 2026-09-27

Un riavvio non fa più perdere il tentativo successivo di una sfida che ne ha più di uno.

### Correzioni

- In una sfida con più tentativi, riavviare la prova ritirava il tentativo e fermava la
  registrazione, così la prova guidata subito dopo non veniva vista. Ora l'app arma subito il
  tentativo successivo e continua a registrare: la prova che parte dopo il riavvio è quel
  tentativo, e una notifica lo dice (*riavvio. Il tentativo 2 di 3 è armato*).

### Modifiche

- La finestra Sfide è più stretta e più alta.

## [0.6.0] - 2026-09-27

Suoni e avvisi per quello che succede mentre guidi, e più controllo su come parte l'app.

### Novità

- Un avviso con suono **prima della partenza** quando il gioco sta caricando una prova diversa
  da quella della sfida: torna al menu, o il tentativo è ritirato.
- Suoni per l'esito di ogni prova (tempo ricevuto, tentativo chiuso, ritiro, avviso, errore),
  perché Windows trattiene le notifiche mentre il gioco è a schermo intero.
- I tempi intermedi vengono letti dal gioco e inviati con ogni prova.
- **Impostazioni**: "Avvia acrk-tray all'accesso a Windows" e "Controlla una volta al giorno se
  ci sono nuove versioni", entrambe disattivabili.

### Modifiche

- Chiudere il gioco durante una prova ora ritira il tentativo (motivo "closed") e la sessione
  aspetta che il gioco riparta.
- A riposo, l'icona nell'area di notifica è il cronometro dell'app in grigio.
- La scorciatoia del segnaposto non c'è più: restano avvio e stop.
- La finestra Sfide spiega che per il time attack si avvia una sessione dal menu, e da lì ogni
  prova che guidi conta.
- L'avvio con Windows ora usa la stessa impostazione dell'app: setup e Impostazioni sono
  d'accordo e l'app non parte mai due volte.

## [0.5.0] - 2026-09-26

Prima versione pubblica.

### Novità

- Installer: setup per utente, senza diritti di amministratore, voce nel menu Start, avvio con
  Windows facoltativo; prima dell'installazione mostra la pagina sui tuoi dati. La
  disinstallazione propone di cancellare impostazioni e sessioni registrate.
- Controllo aggiornamenti: una volta al giorno l'app chiede a GitHub l'ultima versione e, se
  ce n'è una più recente, lo segnala con una notifica e la voce di menu **Scarica
  l'aggiornamento**. L'aggiornamento resta manuale.
- Nuova finestra **Sfide** con l'aspetto del sito: una scheda per prova con condizioni, auto,
  data di chiusura, tentativi e stato colorato; chiara o scura come Windows. Doppio clic su una
  prova pronta per avviare il tentativo.
- La versione dell'app è indicata nel menu e nelle proprietà del file.

### Già presente

- Registra le prove da memoria condivisa e salvataggio, e manda ogni prova conclusa ad ACR
  Challenge una volta collegato il PC al sito; senza rete i risultati aspettano in una coda.
- Sfide con tentativi limitati: armamento, partenza, riavvio e uscita dalla prova comunicati al
  sito; la registrazione avviata da un tentativo si ferma quando il tentativo finisce.
- Screenshot della schermata della sessione inviato con le prove, per verificare meteo e
  configurazione.
- Scorciatoie globali con suoni, interfaccia in cinque lingue.
