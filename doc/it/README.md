![Logo](../../admin/vis-2-widgets-sigenergy.png)
# ioBroker.vis-2-widgets-sigenergy

[![Versione NPM](https://img.shields.io/npm/v/iobroker.vis-2-widgets-sigenergy.svg)](https://www.npmjs.com/package/iobroker.vis-2-widgets-sigenergy)
[![Download](https://img.shields.io/npm/dm/iobroker.vis-2-widgets-sigenergy.svg)](https://www.npmjs.com/package/iobroker.vis-2-widgets-sigenergy)
![Numero di installazioni](https://iobroker.live/badges/vis-2-widgets-sigenergy-installed.svg)
![Versione corrente nel repository stabile](https://iobroker.live/badges/vis-2-widgets-sigenergy-stable.svg)

[![NPM](https://nodei.co/npm/iobroker.vis-2-widgets-sigenergy.png?downloads=true)](https://nodei.co/npm/iobroker.vis-2-widgets-sigenergy/)

**Test:** ![Test e Release](https://github.com/ssbingo/ioBroker.vis-2-widgets-sigenergy/workflows/Test%20and%20Release/badge.svg)

## Adattatore vis-2-widgets-sigenergy per ioBroker

Set di widget VIS-2 per l'adattatore di accumulo energetico Sigenergy (`ioBroker.sigenergy`).
Contiene 11 widget per la visualizzazione e il controllo del flusso energetico, della casa energetica, dello stato della batteria, della potenza in tempo reale, delle statistiche giornaliere, del caricatore AC, del caricatore DC, dell'inverter, della panoramica dei micro-inverter SigenMicro, delle stringhe fotovoltaiche e del livello di carica del veicolo.

Dalla versione 2.0.0 i widget sono un set di widget React nativo per vis-2 (React 19, MUI 9).

## Requisiti

- ioBroker con l'adattatore `sigenergy` installato e configurato
- Adattatore ioBroker VIS-2 (≥ 2.20.0) — vis-2 2.20 è la prima versione basata su React 19 e MUI 9
- La VIS classica (vis-1) non è supportata

## Aggiornamento dalla 1.x

- I widget esistenti continuano a funzionare senza doverli posizionare di nuovo: gli ID dei widget e tutte le impostazioni (ID oggetto, titoli, modalità scura, nomi) sono gli stessi di prima.
- vis-2 deve prima essere aggiornato alla versione 2.20.0 o successiva. Le versioni precedenti di vis-2 utilizzano React 18 e non possono caricare questo set di widget.
- Tutti i testi seguono la lingua di vis-2 (11 lingue). I titoli inseriti dall'utente vengono mantenuti; un titolo vuoto mostra il titolo predefinito nella lingua dell'utente.
- Le spiegazioni dello stato (caricatore AC/DC) vengono mostrate come suggerimento a comparsa che non viene più tagliato dal widget e rimane leggibile con qualsiasi dimensione del widget.

## Widget

### Diagramma del flusso energetico
Mostra il flusso energetico corrente tra pannelli solari, batteria, rete e casa come diagramma SVG animato.
Frecce animate visualizzano le connessioni attive in tempo reale.

**OID:** `pvPower`, `essPower`, `gridActivePower`, `housePower`, `essSoc`

![Diagramma del flusso energetico](../../img/widget-energiefluss.png)

#### Direzioni del flusso

| Punto dati | Valore > 0 | Valore < 0 |
|---|---|---|
| `essPower` | Batteria in carica → freccia dal centro alla batteria | Batteria in scarica → freccia dalla batteria al centro |
| `gridActivePower` | Prelievo dalla rete → freccia dalla rete al centro | Immissione in rete → freccia dal centro alla rete |
| `pvPower` | PV produce → freccia dal PV al centro | — |
| `housePower` | Casa consuma → freccia dal centro alla casa | — |

### Casa energetica
Mostra il flusso di energia come una casa isometrica con garage, auto e i dispositivi Sigenergy: PV sul tetto, batteria SigenStor e gateway sulla parete della casa, wallbox AC sul garage, caricatore DC davanti, un impianto da balcone con SigenMicro sul tetto del garage e l'allacciamento alla rete. Tratti animati scorrono lungo i cavi nella direzione del flusso di energia, più veloci quanto maggiore è la potenza. Giorno e notte seguono il sole nel luogo delle impostazioni di sistema di ioBroker. Tutto è disegnato in grafica vettoriale, quindi il widget resta nitido a qualsiasi dimensione e mantiene le proporzioni.

**OIDs:** `pvPower`, `housePower`, `essPower`, `essSoc`, `gridActivePower`, `acCharger.chargingPower`, `acCharger.systemState`, `dcCharger.outputPower`, `dcCharger.runningState`, `sigenmicro.totalPower`; facoltativo: temperatura esterna (`oid_temp`) e un testo di stato (`oid_status`)

![Casa energetica di giorno](../../img/widget-energiehaus.png)
![Casa energetica di notte](../../img/widget-energiehaus-nacht.png)
![Casa energetica sotto la pioggia](../../img/widget-energiehaus-regen.png)

| Impostazione | Predefinito | Descrizione |
|---|---|---|
| sig_daynight | Automatico | Automatico (posizione del sole), sempre giorno o sempre notte |
| sig_animation | attivo | Flusso animato lungo i cavi |
| `sig_show_garage`, `sig_show_car`, `sig_show_ac`, `sig_show_dc`, `sig_show_micro` | attivo | Mostrare o nascondere garage, auto, caricatore AC, caricatore DC e impianto da balcone. L'impianto da balcone richiede il garage; senza garage la wallbox AC è sulla parete della casa |

**Meteo (facoltativo):** con uno stato meteo il cielo segue il tempo reale — sole, nuvole, pioggia, neve, nebbia o temporale; senza resta sereno. Viene usato il codice indipendente dalla lingua dell'adattatore meteo; anche i testi meteo in inglese vengono riconosciuti.

| Adattatore | Condizioni meteo | Nuvolosità (%) | Precipitazioni (mm/h) | Codice meteo numerico |
|---|---|---|---|---|
| open-meteo-weather | `…weather.current.weather_code` | `…weather.current.cloud_cover` | `…weather.current.precipitation` | Automatico |
| openweathermap | `forecast.current.icon` | `forecast.current.clouds` | `forecast.current.precipitation` | Automatico |
| daswetter | `location_1.ForecastHourly.Current.symbol` | `…Current.clouds` | `…Current.rain` | Simbolo DasWetter |

daswetter scrive il canale `Current` solo con l'opzione di copiare l'ora attuale; altrimenti usare `ForecastHourly.Hour_1`. Funziona anche `symbol_URL`, con il codice su Automatico.

Nuvolosità e precipitazioni affinano le condizioni o le sostituiscono; le precipitazioni a 1 °C o meno vengono disegnate come neve.

### Stato batteria e previsioni
Mostra SOC, SOH, potenza di carica e previsioni per il tempo di ricarica completa, l'autonomia residua, l'autoconsumo e il tasso di autosufficienza.

**OID:** `essSoc`, `essSoh`, `essPower`, `batteryTimeToFull`, `batteryTimeRemaining`, `selfConsumptionRate`, `autarkyRate`

![Stato batteria e previsioni](../../img/widget-batterie.png)

### Potenza in tempo reale
Vista elenco compatta di tutti i valori di potenza attuali con indicatori di direzione codificati a colori.

**OID:** `pvPower`, `essPower`, `gridActivePower`, `housePower`, `essSoc`

![Potenza in tempo reale](../../img/widget-leistung.png)

### Statistiche energetiche
Riepilogo giornaliero con tasso di autosufficienza, autoconsumo, storico SOC, energia di carica/scarica e copertura della batteria.

**OID:** `autarkyRate`, `selfConsumptionRate`, `dayMaxSoc`, `dayMinSoc`, `essDailyChargeEnergy`, `essDailyDischargeEnergy`, `batteryCoverageToday`, `batteryDailyChargeTime`

![Statistiche energetiche](../../img/widget-statistiken.png)

### Caricatore AC (Sigen EVAC)
Monitoraggio e controllo del caricatore AC Sigenergy (EVAC). Mostra la potenza di carica, lo stato del sistema, la potenza nominale, la corrente nominale e il consumo totale di energia. Gli allarmi sono evidenziati a colori. Il badge di stato mostra lo stato di carica semplificato secondo IEC 61851-1 (Inizializzazione, Libero, Collegato, In carica, Errore); passando il mouse sopra viene mostrata una spiegazione dettagliata dello stato attuale. La corrente di carica è regolabile tramite cursore (da 6 A fino alla corrente nominale del caricatore); il limite superiore può essere ulteriormente limitato tramite l'impostazione del widget `sig_maxCurrent`. Durante una carica attiva il pulsante Start è bloccato e il pulsante Stop è evidenziato.

**OID:** `acCharger.systemState`, `acCharger.chargingPower`, `acCharger.totalEnergyConsumed`, `acCharger.ratedPower`, `acCharger.ratedCurrent`, `acCharger.alarm1/2/3`, `acCharger.control.startStop`, `acCharger.control.outputCurrent`

![Caricatore AC](../../img/widget-ac-charger.png)

### Caricatore DC
Monitoraggio e controllo del caricatore DC Sigenergy. Mostra la potenza di uscita, il SOC del veicolo con barra di avanzamento, la tensione della batteria del veicolo, la corrente di carica e l'energia e la durata della sessione di carica corrente. Il badge di stato mostra lo stato operativo della stazione di ricarica (`dcCharger.runningState`: libero, collegato/preparazione, programmato, in carica, in scarica, terminato, avviso, guasto/non disponibile); passando il mouse sopra viene mostrata una spiegazione dettagliata. Durante una carica o scarica attiva il pulsante Start è bloccato e il pulsante Stop è evidenziato. Se l'OID di stato non è impostato, viene derivato dall'OID della potenza di uscita; senza valore di stato il badge ripiega sulla potenza di uscita e il tooltip spiega il motivo in base alla versione di protocollo rilevata dall'adapter.

**OID:** `dcCharger.runningState`, `dcCharger.outputPower`, `dcCharger.vehicleSoc`, `dcCharger.vehicleBatteryVoltage`, `dcCharger.chargingCurrent`, `dcCharger.currentChargingCapacity`, `dcCharger.currentChargingDuration`, `dcCharger.control.startStop`, `info.protocolVersion` (`oid_protocol`)

![Caricatore DC](../../img/widget-dc-charger.png)

### Inverter
Monitoraggio e controllo completi dell'inverter con navigazione a schede. Mostra lo stato operativo, i dati di potenza, le temperature della batteria, le tensioni di fase, tutti i 5 registri di allarme e le informazioni sul dispositivo (modello, numero di serie, firmware).

| Scheda | Contenuto |
|---|---|
| **Potenza** | Potenza attiva, potenza PV, potenza di carica/scarica batteria, cursore quota di potenza (da −100 % a +100 %) |
| **Batteria** | SOC e SOH con barre, temperatura/tensione media delle celle, temperatura max./min. |
| **Rete** | Tensioni di fase L1/L2/L3, frequenza di rete, fattore di potenza, temperatura interna PCS |
| **Allarmi** | 5 registri di allarme (PCS ×2, ESS, gateway, caricatore DC) con codice hex e marcatura a colori |
| **Info** | Tipo di modello, numero di serie, versione firmware, interruttore Remote-EMS |

![Inverter](../../img/widget-inverter.png)

**OID:** `inverter.activePower`, `inverter.pvPower`, `inverter.essChargeDischargePower`, `inverter.runningState`, `inverter.essBatterySoc/Soh`, `inverter.essAvgCellTemperature/Voltage`, `inverter.phaseA/B/CVoltage`, `inverter.gridFrequency`, `inverter.pcsInternalTemp`, `inverter.alarm1–5`, `inverter.firmwareVersion`, `inverter.modelType`, `inverter.serialNumber`, `inverter.control.startStop`, `plant.control.remoteEmsEnable`, `inverter.control.activePowerPercent`

### PV Power
Visualizzazione fino a 3 stringhe PV con valori di potenza in tempo reale e frecce di flusso animate verso l'inverter ibrido. I colori delle frecce cambiano dinamicamente in base alla potenza (arancione <1 kW, giallo <2 kW, verde >2 kW).

#### Impostazioni del widget
| Parametro | Tipo | Predefinito | Descrizione |
|---|---|---|---|
| oid_pv1 … oid_pv3 | OID | sigenergy.0.plant.pv1Power … pv3Power | OID potenza per stringa PV |
| oid_pvtotal | OID | sigenergy.0.plant.pvPower | OID potenza PV totale |
| sig_title | testo | PV Power | Titolo del widget |
| sig_name1 … sig_name3 | testo | String 1 … String 3 | Nomi configurabili per stringa |
| sig_darkmode | checkbox | true | Modalità scura / chiara |

![PV Power](../../img/PV-PowerOverview.png)

**OIDs:** `plant.pv1Power`, `plant.pv2Power`, `plant.pv3Power`, `plant.pvPower`

### Panoramica SigenMicro
Panoramica e vista di dettaglio dei micro-inverter SigenMicro. Dalla versione 3.5.0 di `ioBroker.sigenergy` l'adattatore li legge tramite il cloud Sigenergy (scheda «SigenMicro (Cloud)» nelle impostazioni dell'adattatore) e crea un dispositivo per ogni micro-inverter in `sigenergy.0.sigenmicro.<numero di serie>`. **Richiede `ioBroker.sigenergy` ≥ 3.5.0 con il cloud attivato.** Il cloud viene interrogato ogni 300 s (OpenAPI) o 60 s (interfaccia dell'app), quindi il widget non può aggiornarsi più velocemente.

| Scheda | Contenuto |
|---|---|
| **Overview** | Tutti i dispositivi come bus AC animato con lo stato di ciascuno; riquadri per potenza AC (totale dell'adattatore `sigenmicro.totalPower`, altrimenti somma dei dispositivi), produzione di oggi, produzione totale e dispositivi online |
| **una scheda per dispositivo** | Immagine, nome, potenza nominale, numero di serie, firmware, ora dell'ultimo aggiornamento dal cloud, badge di stato, tutti i valori istantanei con unità e OID, e gli ingressi FV pv1 … pv4 segnalati dall'adattatore |

#### Stato
| Stato | Condizione | Visualizzazione |
|---|---|---|
| Producing | `online` = true, `activePower` > 0 | verde, bus animato |
| Online | `online` = true, `activePower` = 0 | blu |
| Offline | `online` = false — normale di notte | grigio |
| No data | nessun valore ancora ricevuto | grigio |

Se `info.cloudConnection` è `false`, il widget mostra l'avviso «Cloud connection lost», perché i valori potrebbero non essere aggiornati.

#### Layout dinamico
| Dispositivi | Righe | Dimensione immagine |
|---|---|---|
| 1–5 | 1 riga | 80 × 90 px |
| 6–10 | 1 riga | 52 × 60 px |
| 11–15 | 2 righe | 46 × 52 px |
| 16–20 | 2 righe | 40 × 46 px |

#### Impostazioni del widget
| Parametro | Tipo | Predefinito | Descrizione |
|---|---|---|---|
| micro_count | numero (1–20) | 3 | Numero di micro-inverter da visualizzare |
| sig_title | testo | SigenMicro Micro-Inverter | Titolo del widget |
| sig_darkmode | checkbox | true | Modalità scura / chiara |
| micro_device1 … micro_device20 | selezione | — | Micro-inverter dall'elenco dei dispositivi SigenMicro delle istanze sigenergy (numero di serie e nome). Il widget legge da solo tutti gli stati del dispositivo. I widget della 1.x mantengono la selezione di stato precedente |
| micro_take_all | pulsante | — | Acquisisce in una volta tutti i dispositivi SigenMicro dell'account (numero e selezione) |
| micro_name1 … micro_name20 | testo | — | Nome visualizzato del dispositivo (predefinito: Micro 01, Micro 02, …) |

![Panoramica SigenMicro — Overview](../../img/widget-microinverter_01.png)

![Panoramica SigenMicro — Dettaglio](../../img/widget-microinverter_02.png)

**Stati per dispositivo (`sigenergy.0.sigenmicro.<serial>`):**
online, activePower, reactivePower, pvPower, pv1…pv4.voltage / current / power, gridVoltage, gridCurrent, gridFrequency, powerFactor, temperature, insulationResistance, dailyYield, totalYield, serialNumber, firmware, ratedPower, lastUpdate

**Inoltre:** `sigenergy.0.sigenmicro.totalPower`, `sigenergy.0.info.cloudConnection` — l'istanza viene presa dall'OID selezionato

> **Aggiornamento dalla 1.8.x:** i precedenti stati Modbus (`runningState`, `outputPower`, `mppt*`, `modelType` …) non esistono più nell'adattatore. Scegliere di nuovo i micro-inverter nelle impostazioni del widget — dall'elenco o con «Acquisire tutti i SigenMicro».

### Livello di carica del veicolo (EV SOC)
Mostra un'immagine del veicolo configurabile (ad es. Fiat 500e) come elemento visivo centrale. Un badge colorato in alto a destra mostra un simbolo di fulmine, il livello di carica attuale in percentuale e l'etichetta «CARICA» (tradotta). Una barra di avanzamento in basso riflette il SOC attuale. Quando lo stato di carica opzionale è attivo, il badge emette un bagliore verde pulsante.

#### Logica dei colori
| Livello di carica | Colore |
|---|---|
| ≤ 15 % | Rosso (#f87171) |
| ≤ 35 % | Giallo (#fbbf24) |
| > 35 % | Verde (#4ade80) |

![EV SOC](../../img/widget-autoLadestand.png)

**OIDs:** `oid_ev_soc`, `oid_charging`

## Aspetto

Tutti i widget supportano una **modalità chiara e scura**, commutabile tramite l'impostazione widget `Modalità scura`. I widget si adattano alle loro dimensioni: larghezza e altezza seguono il widget in modo indipendente, mentre il testo mantiene le sue proporzioni.

## Changelog
### 2.2.1 (2026-12-17)
* (ssbingo) **Inverter: Remote EMS usa uno stato esistente.** `inverter.control.remoteEmsDispatchEnable` è stato rimosso dal protocollo Modbus (V2.8) e dall'adattatore; il valore predefinito è ora `plant.control.remoteEmsEnable`, che cambia la modalità di funzionamento dell'intero impianto. Nei widget esistenti l'interruttore è nascosto finché questo stato non viene scelto nelle impostazioni del widget
* (ssbingo) Panoramica SigenMicro: la scelta di un dispositivo ora rimuove davvero il vecchio stato (ad es. `sigenmicro.11.outputPower`) dal widget. I resti delle versioni precedenti vengono rimossi quando il widget è selezionato nell'editor e si apre il gruppo delle impostazioni
* (ssbingo) Inverter: il pulsante Stop di un inverter in funzione invia sempre l'arresto; prima poteva inviare l'avvio
* (ssbingo) Dipendenze aggiornate

### 2.2.0 (2026-11-18)
* (ssbingo) **La casa energetica mostra il tempo reale:** con uno stato meteo (codice WMO di open-meteo-weather, icona o id OpenWeatherMap, simbolo DasWetter, icona AccuWeather o un testo in inglese), facoltativamente nuvolosità e precipitazioni, il cielo mostra sole, nuvole, pioggia, neve, nebbia o temporale invece di sempre il sole; il simbolo accanto alla temperatura segue il tempo

### 2.1.0 (2026-11-18)
* (ssbingo) **Nuovo widget "Casa energetica":** il flusso di energia come casa isometrica con garage, auto, PV sul tetto, SigenStor e gateway sulla parete, wallbox AC, caricatore DC, un impianto da balcone con SigenMicro sul tetto del garage e l'allacciamento alla rete; cavi animati nella direzione del flusso, giorno e notte secondo la posizione del sole, temperatura esterna e testo di stato facoltativi, ogni parte può essere nascosta

### 2.0.2 (2026-11-18)
* (ssbingo) SigenMicro: nuova barra delle schede — "Panoramica" mantiene la sua larghezza, le schede dei dispositivi si dividono il resto in colonne uguali e non escono più dal widget; fino a 3 dispositivi le schede mostrano i nomi, con più dispositivi numeri compatti 01, 02 … (come sui nodi, nome come suggerimento); oltre 10 dispositivi due righe come i nodi
* (ssbingo) SigenMicro: le etichette si trovano esattamente sotto i loro nodi, ogni riga di etichette subito sotto la sua riga di nodi; un clic su un nodo o un'etichetta apre la scheda di dettaglio del dispositivo; contrasto migliore dei testi dei riquadri; se più dispositivi selezionati riportano lo stesso nome, viene mostrato il numero di serie
* (ssbingo) Widget allungati: i testi non vengono più compressi due volte, i testi centrati restano centrati e i titoli di caricatore AC/DC, inverter e batteria, nonché il badge di stato e l'intestazione di sezione di SigenMicro, mantengono le proporzioni

### 2.0.1 (2026-11-17)
* (ssbingo) Screenshot del README rinnovati: tutti i widget come li mostra il set di widget React in vis-2 2.20, con testi in inglese
* (ssbingo) Dipendenze aggiornate (vite 7.3.8, `@iobroker/gui-components` 10.4.6, `@iobroker/testing` 6.3.2)

### 2.0.0 (2026-11-17)
* (ssbingo) **Breaking:** i widget sono ora un set di widget React nativo per vis-2 (React 19, MUI 9) e richiedono vis-2 2.20.0 o successivo. La VIS classica (vis-1) non è più supportata
* (ssbingo) I widget esistenti continuano a funzionare senza doverli posizionare di nuovo: gli ID dei widget e tutte le impostazioni sono invariati
* (ssbingo) Tutti i testi sono tradotti nelle 11 lingue di ioBroker (in precedenza per lo più in tedesco). I titoli inseriti vengono mantenuti; un titolo vuoto mostra il titolo predefinito nella lingua dell'utente
* (ssbingo) Caricatore AC/DC: la spiegazione dello stato è un suggerimento a comparsa MUI che non viene più tagliato dal widget; la corrente di carica e la quota di potenza EMS sono cursori MUI che scrivono il valore al rilascio
* (ssbingo) L'editor di vis-2 non invia più comandi; un clic lì seleziona soltanto il widget
* (ssbingo) Flusso energetico: l'impostazione «Flusso animato» ora ha effetto
* (ssbingo) SigenMicro: la scheda dei dettagli mostra i valori su tre colonne, l'ID oggetto su una sola riga
* (ssbingo) SigenMicro: i micro-inverter si scelgono nell'editor per dispositivo (numero di serie e nome) tra i dispositivi SigenMicro delle istanze sigenergy; il widget legge da solo tutti gli stati. Nuovo pulsante «Acquisire tutti i SigenMicro» che acquisisce tutti i dispositivi in una volta. I widget della 1.x continuano a funzionare con la selezione di stato precedente
* (ssbingo) Compilazione con Vite e federazione dei moduli; i widget sono stati testati in vis-2 2.20.11

### 1.9.1 (2026-11-17)
* (ssbingo) vis-2 2.20.x: i widget applicano di nuovo da soli `box-sizing: border-box` al proprio contenuto. vis-2 2.20 non carica più il `CssBaseline` di MUI, che finora impostava l'intero documento su border-box, per cui schede, riquadri e pulsanti con spaziatura interna potevano risultare più larghi del previsto. La regola vale solo per questo set di widget; il set non contiene codice React/MUI e funziona come set di widget vis classico con vis-2 2.20 (React 19, MUI 9)

### 1.9.0 (2026-11-17)
* (ssbingo) **Panoramica SigenMicro rielaborata per il nuovo collegamento cloud di `ioBroker.sigenergy` 3.5.0.** Il widget legge ora `sigenergy.0.sigenmicro.<numero di serie>.*` (online, activePower, pvPower, ingressi FV pv1…pv4, valori di rete, temperatura, resistenza di isolamento, produzione, firmware, potenza nominale, ultimo aggiornamento), il totale dell'account `sigenmicro.totalPower` e `info.cloudConnection`. Il precedente modello di registri Modbus (`runningState`, `outputPower`, `mppt*`, `modelType`) è stato rimosso
* (ssbingo) SigenMicro: stato ricavato da `online` e dalla potenza AC (Producing / Online / Offline / No data), avviso in caso di perdita della connessione cloud, ora dell'ultimo aggiornamento dal cloud e potenza nominale nella scheda di dettaglio, ingressi FV mostrati solo se segnalati, nuovo nome visualizzato facoltativo per dispositivo (`micro_nameN`), tutti i testi del widget in inglese
* (ssbingo) SigenMicro: l'OID di ancoraggio può essere qualsiasi stato del micro-inverter; gli stati derivati vengono ora sottoscritti tramite `vis.conn.subscribe` (VIS sottoscrive solo gli OID degli attributi) e rilasciati quando il widget viene rimosso. **Dopo l'aggiornamento selezionare di nuovo per ogni `oid_microN` uno stato in `sigenergy.0.sigenmicro.<numero di serie>`**
* (ssbingo) CI: workflow di unione automatica di Dependabot aggiornato dal modello ioBroker — usa `pull_request` invece di `pull_request_target` (#46, #47); `@iobroker/testing` aggiornato da 6.2.1 a 6.3.1

### 1.8.11 (2026-09-12)
* (ssbingo) CI: i test del pacchetto vengono ora eseguiti con Node.js 22, 24 e 26 (nuovo job `adapter-tests`, repository checker #41); `@iobroker/testing` aggiornato da 5.3.0 a 6.2.1

### 1.8.10 (2026-09-07)
* (ssbingo) Rimossa la voce `admin` da `globalDependencies`: un set di widget non ha un'interfaccia di amministrazione, quindi non è necessario richiedere alcuna versione di admin (repository checker S1091)

### 1.8.9 (2026-09-07)
* (ssbingo) Caricatore DC: una stazione che contrassegna il registro dello stato operativo come non valido non appare più con un badge rosso «Unbekannt». Il protocollo Sigenergy segnala «registro non valido» impostando tutti i bit, e un SigenStor EC **con** caricatore DC risponde così per il registro 31513 mentre i registri vicini (potenza nominale, produzione FV, contatori) si leggono normalmente. In tal caso il badge viene derivato dalla potenza di uscita e il tooltip chiarisce che non si tratta né di un problema dell'adapter né di configurazione
* (ssbingo) Caricatore DC: viene riconosciuto anche il valore grezzo 65535, così il badge è corretto anche con versioni dell'adapter precedenti alla 3.3.1, che passano il valore invece di non riportarne alcuno
* (ssbingo) Caricatore DC: nuova impostazione OID `oid_protocol` (predefinita `sigenergy.0.info.protocolVersion`). Finora la versione del protocollo veniva derivata solo dal prefisso dell'istanza; VIS non sottoscrive un tale OID, `vis.states` restava vuoto e il tooltip affermava «versione di protocollo non ancora rilevata» benché l'adapter avesse rilevato V2.9 all'avvio. Dichiarata come normale attributo `/id` viene sottoscritta come ogni altro OID
* (ssbingo) Caricatore DC: se la versione del protocollo non è leggibile, il tooltip non afferma più che non ne sia stata rilevata alcuna, ma dice che qui non è leggibile e rimanda alla nuova impostazione
* (ssbingo) Caricatore DC: riformulato il tooltip mostrato quando l'adapter non riporta alcuno stato sebbene il dispositivo annunci il protocollo V2.8 o successivo; non afferma più che serva un aggiornamento dell'adapter, dato che la stazione stessa può contrassegnare il registro come non valido

### 1.8.8 (2026-09-07)
* (ssbingo) Caricatore DC: se l'OID di stato non è impostato, viene derivato dall'OID della potenza di uscita (…dcCharger.outputPower → …dcCharger.runningState), così i widget inseriti prima della 1.8.7 mostrano lo stato operativo senza modifiche
* (ssbingo) Caricatore DC: se non è disponibile alcuno stato operativo, il tooltip spiega il motivo in base alla versione di protocollo rilevata dall'adapter (`info.protocolVersion` / `info.protocolLevel`): il registro 31513 richiede il protocollo Sigenergy V2.8; da V2.8 in poi rimanda al log dell'adapter o a un aggiornamento dell'adapter; la potenza di uscita negativa viene mostrata come scarica

### 1.8.7 (2026-09-07)
* (ssbingo) Caricatore DC: nuovo OID di stato `dcCharger.runningState` (predefinito) – il badge di stato mostra ora lo stato operativo della stazione di ricarica (libero, collegato/preparazione, programmato, in carica, in scarica, terminato, avviso, guasto/non disponibile) con una spiegazione dettagliata come tooltip; senza l'OID il badge viene derivato come prima dalla potenza di uscita
* (ssbingo) Caricatore DC: durante una carica o scarica attiva il pulsante Start è bloccato e il pulsante Stop è evidenziato; la potenza di uscita negativa (scarica) viene mostrata in viola

### 1.8.6 (2026-09-07)
* (ssbingo) Caricatore AC: il tooltip del badge di stato viene ora mostrato come popup separato con dimensione del carattere fissa e sfondo opaco, quindi resta leggibile indipendentemente dalla dimensione del widget e non viene più coperto dal contenuto del widget
* (ssbingo) Caricatore AC: durante una carica attiva il pulsante Start è bloccato e il pulsante Stop è evidenziato
* (ssbingo) Il set di widget ora riporta la versione corretta nella console del browser

### 1.8.5 (2026-09-07)
* (ssbingo) Caricatore AC: il cursore della corrente di carica è ora limitato alla corrente nominale del caricatore; nuova impostazione del widget `sig_maxCurrent` per un limite superiore manuale (evita errori Modbus impostando valori superiori alla corrente nominale)
* (ssbingo) Caricatore AC: lo stato del sistema copre ora tutti gli stati IEC 61851-1 (0–7: inizializzazione, libero, collegato, in carica, errore); passando il mouse sul badge di stato viene mostrata una spiegazione dettagliata

### 1.8.4 (2026-09-04)
* (ssbingo) Requisito minimo di admin abbassato a >=7.8.23 (admin 8 non è più necessario)
* (ssbingo) CI: ioBroker/testing-action-deploy bloccato alla versione maggiore v1; corretto il workflow di auto-merge di Dependabot
* (ssbingo) Dipendenze aggiornate: @tsconfig/node22 22.0.6, @alcalzone/release-script-plugin-license 5.2.2

### 1.8.3 (2026-08-05)
* (ssbingo) Requisiti minimi dichiarati: js-controller >=6.0.11, admin >=8.0.0, Node.js >=22
* (ssbingo) Dipendenze aggiornate: actions/checkout 7.0.1, ioBroker/testing-action-deploy 1.5.2, @iobroker/testing 5.3.0

### 1.8.2 (2026-06-28)
* (ssbingo) Azioni CI aggiornate: actions/checkout a v7.0.0, ioBroker/testing-action-deploy a v1.5.0

### 1.8.1 (2026-06-08)
* (ssbingo) Correto errore di sintassi JSON in io-package.json; screenshot del widget aggiunto alla documentazione

### 1.8.0 (2026-06-08)
* (ssbingo) Nuovo widget: "Livello di carica del veicolo" — mostra un'immagine EV configurabile con barra SOC animata, livello di carica a colori (rosso/giallo/verde) e badge di ricarica lampeggiante opzionale

### 1.7.9 (2026-05-27)
* (ssbingo) Rimossi .eslintrc.json e .prettierignore obsoleti

### 1.7.8 (2026-05-27)
* (ssbingo) Aggiunto ESLint, CI aggiornato a Node.js 24; l'adattatore richiede node.js >= 22

### 1.7.7 (2026-04-20)
* (ssbingo) Il testo non si deforma più con il ridimensionamento non uniforme — le lettere mantengono le proporzioni mentre i contenitori continuano a riempire l'area del widget

### 1.7.6 (2026-04-20)
* (ssbingo) Il ridimensionamento è ora non uniforme: larghezza e altezza reagiscono indipendentemente alle variazioni del contenitore, entrambi gli assi restano regolabili singolarmente

### 1.7.5 (2026-04-20)
* (ssbingo) Il ridimensionamento dei widget ora reagisce anche alle variazioni di altezza — il contenuto si ridimensiona proporzionalmente su entrambi gli assi ed è centrato nel widget

### 1.7.4 (2026-04-20)
* (ssbingo) Tutti i 9 widget ora scalano il loro contenuto in modo reattivo con la dimensione del widget (font, spaziature, SVG, immagini)

### 1.7.3 (2026-04-20)
* (ssbingo) Tutti i 9 widget condividono ora uno sfondo unificato basato sul design del widget PV-Power

## Licenza
MIT License

Copyright (c) 2026 ssbingo <s.sternitzke@online.de>

Con la presente si concede gratuitamente a chiunque ottenga una copia di questo software
e dei file di documentazione associati (il «Software»), il permesso di trattare il Software
senza restrizioni, inclusi senza limitazione i diritti di utilizzare, copiare, modificare,
unire, pubblicare, distribuire, concedere in sublicenza e/o vendere copie del Software,
e di permettere alle persone a cui il Software è fornito di fare lo stesso, alle seguenti condizioni:

L'avviso di copyright di cui sopra e questo avviso di autorizzazione devono essere inclusi
in tutte le copie o parti sostanziali del Software.

IL SOFTWARE VIENE FORNITO «COSÌ COM'È», SENZA GARANZIA DI ALCUN TIPO, ESPRESSA O IMPLICITA,
INCLUSE MA NON LIMITATE LE GARANZIE DI COMMERCIABILITÀ, IDONEITÀ PER UNO SCOPO PARTICOLARE
E NON VIOLAZIONE.

## Documentazione

- 🇮🇹 [Italiano](../../doc/it/README.md) — questo file
- 🇩🇪 [Deutsch](../../doc/de/README.md)
- 🇬🇧 [English](../../README.md)
- 🇷🇺 [Русский](../../doc/ru/README.md)
- 🇳🇱 [Nederlands](../../doc/nl/README.md)
- 🇫🇷 [Français](../../doc/fr/README.md)
- 🇪🇸 [Español](../../doc/es/README.md)
- 🇵🇱 [Polski](../../doc/pl/README.md)
- 🇵🇹 [Português](../../doc/pt/README.md)
