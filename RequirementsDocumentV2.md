# Requirements Document - current EZElectronics

Date: 05/05/2024

Version: V1 - description of EZElectronics in CURRENT form (as received by teachers)

| Version number | Change |
| :------------: | :----: |
|    20243004    |   0    |

# Contents

- [Requirements Document - current EZElectronics](#requirements-document---current-ezelectronics)
- [Contents](#contents)
- [Informal description](#informal-description)
- [Stakeholders](#stakeholders)
- [Context Diagram and interfaces](#context-diagram-and-interfaces)
  - [Context Diagram](#context-diagram)
  - [Interfaces](#interfaces)
- [Stories and personas](#stories-and-personas)
  - [Profiling](#profiling)
  - [Personas](#personas)
- [Functional and non functional requirements](#functional-and-non-functional-requirements)
  - [Functional Requirements](#functional-requirements)
  - [Non Functional Requirements](#non-functional-requirements)
- [Table of rights](#Table-of-rights)
- [Use case diagram and use cases](#use-case-diagram-and-use-cases)
  - [Use case diagram](#use-case-diagram)
  - [Use cases](#use-cases)
    - [Use case 1: Registrazione](#use-case-1-registrazione)
    - [Use case 2: Login](#use-case-2-login)
    - [Use case 3: Logout](#use-case-3-logout)
    - [Use case 4: Visualizzazione informazioni utente](#use-case-4-visualizzazione-informazioni-utente)
    - [Use case 5: Cancellazione utenti](#use-case-5-cancellazione-utenti)
    - [Use case 6: Navigazione e-shop](#use-case-6-navigazione-e-shop)
    - [Use case 7: Creazione di un nuovo prodotto](#use-case-7-creazione-di-un-nuovo-prodotto)
    - [Use case 8 : Ricerca di un prodotto con il codice](#use-case-8-ricerca-di-un-prodotto-con-il-codice)
    - [Use case 9: Cancellazione di un prodotto](#use-case-9-cancellazione-di-un-prodotto)
    - [Use case 10: Vendita di un prodotto](#use-case-10-vendita-di-un-prodotto)
    - [Use case 11: Visione dei prodotti](#use-case-11-visione-dei-prodotti)
    - [Use case 12: Aggiunta prodotti in numero](#use-case-12-aggiunta-prodotti-in-numero)
    - [Use case 13: Gestione carrello](#use-case-13-gestione-carrello)
    - [Use case 14: Aggiunta prodotti carrello](#use-case-14-aggiunta-prodotti-carrello)
    - [Use case 15: Rimozione prodotti carrello](#use-case-15-rimozione-prodotti-carrello)
    - [Use case 16: Cancellazione dei carrelli](#use-case-16-cancellazione-dei-carrelli)
    - [Use case 17: Acquisto prodotti](#use-case-17-acquisto-prodotti)
    - [Use case 18: Storico acquisti](#use-case-18-storico-acquisti)
    - [Use case 19: Visualizzazione home page](#use-case-19-visualizzazione-home-page)
    - [Use case 20: Modifica prodotti in vendita](#use-case-20-modifica-prodotti-in-vendita)
    - [Use case 21: Lista dei desideri](#use-case-21-lista-dei-desideri)
    - [Use case 22: Pubblicità sul sito](#use-case-22-pubblicità-sul-sito)
    - [Use case 23: Inserimento recensioni](#use-case-23-inserimento-recensioni)
    - [Use case 24: Filtri di ricerca e ordinamento](#use-case-24-filtri-di-ricerca-e-ordinamento)
- [Glossary](#glossary)
  - [Class Diagram](#class-diagram)
- [System Design](#system-design)
- [Deployment Diagram](#deployment-diagram)

# Informal description

EZElectronics (read EaSy Electronics) is a software application designed to help managers of electronics stores to manage their products and offer them to customers through a dedicated website. Managers can assess the available products, record new ones, and confirm purchases. Customers can see available products, add them to a cart and see the history of their past purchases.

# Stakeholders

|       Stakeholder name       |                                            Description                                            |
| :--------------------------: | :-----------------------------------------------------------------------------------------------: |
|    Utente non registrato     |                     persona generica non registrata con funzionalità ridotte                      |
|      Utente registrato       |               persona generica con account registrato e con funzionalità da utente                |
|      Venditore/Manager       |                               azienda con funzionalità da venditore                               |
|       Security manager       |                           persona con funzionalità da security manager                            |
|         Data analist         |                             persona con funzionalità da data analist                              |
|          Tecnico DB          |                              persona con funzionalità da tecnico DB                               |
|        Programmatore         |                       persona con funzionalità di programmatore di sviluppo                       |
|             CEO              |                 persona generica registrata al sistema con funzionalità da utente                 |
|       Servizio postale       | servizio aziendale di terzi che si occupa dello smistamento prodotti dal mittente al destinatario |
|         Concorrenti          |                   azienda o persona che concorre nel mercato in modo parallelo                    |
|  Servizio per il pagamento   |                  circuito di pagamento di terzi al quale il sistema si appoggia                   |
|   Servizio per il database   |                                 servizi ed entità per il sistema                                  |
| Fornitore corrente elettrica |             azienda terza che si occupano di erogare forniture di corrente elettrica              |
| Fornitore servizio internet  |           azienda terza che si occupano di erogare forniture di connessione ad internet           |

# Context Diagram and interfaces

## Context Diagram

![Context diagram](DiagramsV2/ContextDiagramV2.svg)

## Interfaces

|            Actor            | Physical Interface  |              Logical Interface               |
| :-------------------------: | :-----------------: | :------------------------------------------: |
|           Utenti            |   smartphone / pc   |           gui (mostra i prodotti )           |
|          Venditori          |         pc          |  gui(inserire nuovi prodotti e modificarli)  |
|       Amministrativo        |         pc          | gui( funzionalità mantenimento,analisi dati) |
|      Servizio Postale       | veicoli e magazzini |          intefaccia gestione ordine          |
|     Servizio Pagamento      |      internet       |                   web api                    |
| Servizio database e hosting |      internet       |                   web api                    |
|          Prodotto           |          -          |               id sul database                |

# Stories and personas

### Profiling

- Età: 14+ per gdpr
- Guadagno: non specificato
- Livello di educazione: livello di educazione digitale medio
- Hobbies: elettronica

### Personas

- Liceale interessato che acquista prodotti di elettronica
- Adulto che lavora in un negozio di elettronica e si appoggia ad EzElectronics per vendere i suoi prodotti ed espandere sia i suoi clienti che i guadagni
- Adulto (persona maggiorenne) che ha l'hobby dell'elettronica, che non ha un negozio, ma da appassionato compra nel sito come cliente
- Casalinga a cui servono elettrodomestici
- Aziende o negozi che vogliono fare acquisti per il loro magazzino

# Functional and non functional requirements

## Functional Requirements

|   ID   |                                                                                                                         Description                                                                                                                          |
| :----: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|        |                                                                                                                        Registrazione                                                                                                                         |
|  FR1   |                                                                                                        Gli utenti possono registrarsi come acquirenti                                                                                                        |
| FR1.1  |                                                                              Gli utenti sono identificati da username e password, e possiedono un nome, un cognome ed un ruolo                                                                               |
| FR1.2  |                                                          Gli utenti e i venditori al termine del processo della registrazione devono accettare un contratto per le condizioni di acquisto e vendita                                                          |
| FR1.3  |                                 Gli utenti per registrarsi come venditori devono conttattare per mail il servizio clienti una volta registrati e dopo aver fornito i documenti necessari verranno registrati come venditori.                                 |
|        |                                                                                                                        Autenticazione                                                                                                                        |
|  FR2   |                                                                                                Gli utenti possono fare il login inserendo username e password                                                                                                |
| FR2.1  |                                                                    Gli utenti che hanno effettuato l'accesso come venditori avranno accesso ad una sezione per la gestione delle vendite                                                                     |
|        |                                                                                                                            Logout                                                                                                                            |
|  FR3   |                                                                                            Gli utenti che hanno effettuato l'accesso possono effettuare il logout                                                                                            |
|        |                                                                                                             Visualizzazione informazioni utenti                                                                                                              |
|  FR4   |                                                                                    Gli utenti che hanno effettuato l'accesso possono vedere informazioni sul loro profilo                                                                                    |
| FR4.1  |                                                                                                  Un tecnico può vedere le informazioni di tutti gli utenti                                                                                                   |
| FR4.2  |                                                                                      Un tecnico può vedere le informazioni di tutti gli utenti con uno specifico ruolo                                                                                       |
| FR4.3  |                                                                                              Un tecnico può vedere un utente specifico usando il suo username '                                                                                              |
|        |                                                                                                                     Cancellazione utenti                                                                                                                     |
|  FR5   |                                                                                                      Un tecnico può cancellare un profilo dal database                                                                                                       |
| FR5.1  |                                                                                                   Un tecnico può cancellare tutti i profili dal databasew                                                                                                    |
|        |                                                                                                                      Navigazione e-shop                                                                                                                      |
|  FR6   |                                                                 Gli utenti loggati e non loggati possono navigare sul sito e visualizzare i prodotti, le loro informazioni e il loro prezzo                                                                  |
|        |                                                                                                                Creazione di un nuovo prodotto                                                                                                                |
|  FR7   |                                                                                                          Un venditore può creare un nuovo prodotto                                                                                                           |
| FR7.1  |                                                               Un prodotto è identificato da un codice e possiede prezzo di vendita, categoria, dettagli, data di arrivo, percentuale di sconto                                                               |
|        |                                                                                                                     Cercare un prodotto                                                                                                                      |
|  FR8   |                                                                                         Un utente (anche non registrato) può cercare un prodotto partendo dal codice                                                                                         |
|        |                                                                                                                 Cancellazione di un prodotto                                                                                                                 |
|  FR9   |                                                                                          Un venditore puo cancellare dal db un prodotto che ha messo in vendita DB                                                                                           |
| FR9.1  |                                                                                                    Un tester può cancellare un prodotto specifico dal DB                                                                                                     |
| FR9.2  |                                                                                                        Un tester può cancellare tutti i prodotti dal                                                                                                         |
|        |                                                                                                                    Vendita di un prodotto                                                                                                                    |
|  FR10  |                                                                                                      Un venditore può segnare un prodotto come venduto                                                                                                       |
|        |                                                                                                                     Visione dei prodotti                                                                                                                     |
|  FR11  |                                                                                              Un utente (anche non loggato) può vedere tutti i prodotti del sito                                                                                              |
| FR11.1 |                                                                                     Un utente (anche non loggato) può vedere tutti i prodotti di una specifica categoria                                                                                     |
| FR11.2 |                                                                                       Un utente(anche non loggato) può vedere tutti i prodotti di un modello specifico                                                                                       |
|        |                                                                                                                      Aggiunta prodotti                                                                                                                       |
|  FR12  |                                                                    Un venditore può modificare il numero di prodotti di un modello specifico che ha a disposizione e pronti alla vendita                                                                     |
|        |                                                                                                                      Gestione carrello                                                                                                                       |
|  FR13  |                                                                                       Gli utenti loggati e i venditori possiedono e possono vedere il proprio carrello                                                                                       |
|        |                                                                                                              Aggiunta di prodotti nel carrello                                                                                                               |
|  FR14  |                                                                                Gli utenti loggati e i venditori possono aggiungere o rimuovere prodotti dal proprio carrello                                                                                 |
|        |                                                                                                              Rimozione di prodotti dal carrello                                                                                                              |
|  FR15  |                                                                                     Gli utenti loggati e i venditori possono svuotare completamente il proprio carrello                                                                                      |
|        |                                                                                                                  Cancellaizone dei carrelli                                                                                                                  |
|  FR16  |                                                                                                Un tecnico puo cancellare tutti i carrelli di tutti gli utenti                                                                                                |
|        |                                                                                                                      Acquisto prodotti                                                                                                                       |
|  FR17  |                                                                       Gli utenti loggati e i venditori possono comprare e quindi pagare tutti i prodotti presenti nel proprio carrello                                                                       |
|        |                                                                                                                       Storico acquisti                                                                                                                       |
|  FR18  |                                                                                           Gli utenti loggati e i venditori possono vedere il suo storico acquisti                                                                                            |
|        |                                                                                                                  Visualizzazione home page                                                                                                                   |
|  FR19  |                                                                                                           Gli utenti possono navigare la home page                                                                                                           |
|        |                                                                                                                      Articoli scontati                                                                                                                       |
|  FR20  |                                                               Gli sconti devono essere visualizzati in modo chiaro ai clienti, con le informazioni sul prezzo originale e sul prezzo scontato.                                                               |
|        |                                                                                                                  Aggiunta immagini prodotto                                                                                                                  |
|  FR21  |                                                                                            Il venditore deve poter aggiungere più immagini per ciascun prodotto.                                                                                             |
|        |                                                                                                                     Filtri e ordinamento                                                                                                                     |
|  FR22  |                                                                           I clienti devono poter filtrare i prodotti in base a criteri come categoria, prezzo, marca, sconto, ecc.                                                                           |
|        |                                                                                                                      Lista dei desideri                                                                                                                      |
|  FR23  |                                                             I clienti e i venditori possono creare e gestire una lista dei desideri per salvare i prodotti che desiderano acquistare in futuro.                                                              |
|        |                                                                                                                     Metodi di pagamento                                                                                                                      |
|  FR24  |                                                                                     La vendita può essere processata tramite metodi di pagamento come PayPal, Satispay.                                                                                      |
|        |                                                                                                                     Pubblicità sul sito                                                                                                                      |
|  FR25  | Ogni venditore, pagando un extra, può aggiungere visibilità al prodotto che sta vendendo. Le pubblicità devono essere pertinenti ai prodotti che i clienti stanno visualizzando e devono essere posizionate in aree strategiche del sito, come la home page. |
|        |                                                                                                                          Recensioni                                                                                                                          |
|  FR26  |                                                                                          Gli utenti possono inserire recensioni per i prodotti che hanno acquistato                                                                                          |
| FR26.1 |                                                                                                  Gli utenti possono visualizzare le recensioni dei prodotti                                                                                                  |

## Non Functional Requirements

|    ID    |     Type     |                                                            Description                                                            | Refers to |
| :------: | :----------: | :-------------------------------------------------------------------------------------------------------------------------------: | :-------: |
|   NFR1   |  usabilità   |                                                                                                                                   |           |
|  NFR1.1  |              |                              per gli utenti e i responsabili dei negozi non è richiesto il training                               |  all FR   |
|  NFR1.2  |              |                                    l'apertura del sito non deve richiedere più di 2.0 secondi                                     |  all FR   |
|  NFR1.3  |              |                      l'applicazione non deve richiedere training per utenti che devono cambiare piattaforma                       |  all FR   |
|   NFR2   |  efficienza  |                                                                                                                                   |           |
|  NFR2.1  |              |                       tutte le funzionalità della app devono completarsi in un tempo minore di 0.5 secondi                        |  all FR   |
|  NFR2.2  |              |                       la pagina del browser non deve usare più di 200MB di RAM e non sovraccaricare la CPU                        |  all FR   |
|  NFR2.3  |              |  I server non devono consumare più di 500W/h per 150.000 visite mensili (calcolo effettuato con https://www.websitecarbon.com/)   |  all FR   |
|   NFR3   | affidabilità |                                                                                                                                   |           |
|  NFR3.1  |              |                                      ogni utente non deve riscontrare più di un bug all'anno                                      |  all FR   |
|  NFR3.2  |              |                                   i server non possono essere down per più di 60 minuti al mese                                   |  all FR   |
|  NFR3.3  |              |                        i venditori devono confermare o non confermare gli ordini entro 1 giorno lavorativo                        |  all FR   |
|   NFR4   |  Sicurezza   |                                                                                                                                   |           |
|  NFR4.1  |              |                                    i venditori non devono vendere prodotti dannosi o manomessi                                    |   FR10    |
|  NFR4.2  |              |                               i venditori devono rispettare le condizioni contrattuali degli utenti                               |   FR10    |
|  NFR4.3  |              |                                 il sistema deve proteggere le informazioni sensibili degli utenti                                 |  all FR   |
|   NFR5   | Portabilità  |                                                                                                                                   |           |
|  NFR5.1  |              |              l'applicazione web deve essere disponibile per i seguenti browser: Chrome, Firefox, Edge, Safari, Opera              |  all FR   |
|  NFR5.2  |              | l'applicazione PC supporta i seguentu OS: Windows 10 (e successivi), MacOs Sierra (e successivi), Linux (kernel), Tablet e mobile |  all FR   |
|          |   Dominio    |                                                                                                                                   |           |
| Domain 1 |              |                                         la valuta è in euro e l'IVA è compresa nel prezzo                                         |  all FR   |

# Table of rights

|   ID   | Utente non registrato | Utente registrato | Utente venditore | Tester |
| :----: | :-------------------: | :---------------: | :--------------: | :----: |
|  FR1   |           X           |                   |                  |        |
| FR1.1  |           X           |                   |                  |        |
| FR1.2  |           X           |                   |                  |        |
|  FR2   |                       |         X         |        X         |   X    |
| FR2.1  |                       |                   |        X         |   X    |
|  FR3   |                       |         X         |        X         |   X    |
|  FR4   |                       |         X         |        X         |   X    |
| FR4.1  |                       |                   |                  |   X    |
| FR4.2  |                       |                   |                  |   X    |
| FR4.3  |                       |                   |                  |   X    |
|  FR5   |                       |                   |                  |   X    |
| FR5.1  |                       |                   |                  |   X    |
|  FR6   |           X           |         X         |        X         |   X    |
|  FR7   |                       |                   |        X         |   X    |
| FR7.1  |                       |                   |        X         |   X    |
|  FR8   |           X           |         X         |        X         |   X    |
|  FR9   |                       |                   |        X         |   X    |
| FR9.1  |                       |                   |                  |   X    |
| FR9.2  |                       |                   |                  |   X    |
|  FR10  |                       |                   |        X         |   X    |
|  FR11  |           X           |         X         |        X         |   X    |
| FR11.1 |           X           |         X         |        X         |   X    |
| FR11.2 |           X           |         X         |        X         |   X    |
|  FR12  |                       |                   |        X         |   X    |
|  FR13  |                       |         X         |        X         |   X    |
|  FR14  |                       |         X         |        X         |   X    |
|  FR15  |                       |         X         |        X         |   X    |
|  FR16  |                       |                   |                  |   X    |
|  FR17  |                       |         X         |        X         |   X    |
|  FR18  |                       |         X         |        X         |   X    |
|  FR19  |           X           |         X         |        X         |   X    |
|  FR20  |           X           |         X         |        X         |   X    |
|  FR21  |                       |                   |        X         |   X    |
|  FR22  |           X           |         X         |        X         |   X    |
|  FR23  |                       |         X         |        X         |   X    |
|  FR24  |                       |         X         |        X         |   X    |
|  FR25  |                       |                   |        X         |   X    |
|  FR26  |                       |         X         |        X         |   X    |
| FR26.1 |           X           |         X         |        X         |   X    |

# Use case diagram and use cases

## Use case diagram

![Use case diagram](DiagramsV2/UseCaseDiagramV2.svg)

## Use cases

### **Use case 1: Registrazione**

| **Actors involved**  | Utente non registrato                                                                                                                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’username dell’utente non è registrato sul sistema                                                                                                                                               |
| **Post condition**   | L’username dell’utente è registrato sul sistema                                                                                                                                                   |
| **Nominal scenario** | 1. L’utente accede al sito                                                                                                                                                                        |
|                      | 2. L’utente clicca sul pulsante account per la registrazione                                                                                                                                      |
|                      | 3. L’utente clicca sul pulsante Join us Now per la registrazione                                                                                                                                  |
|                      | 4. L’utente inserisce i dati nei campi del sistema e clicca il pulsante sign in                                                                                                                   |
|                      | 5. Il sistema salva le informazioni                                                                                                                                                               |
|                      | 6. L’utente torna nella schermata di login                                                                                                                                                        |
| **Variants**         | Se un utente registrato vuole registrarsi come venditore invia una e-mail al servizio clienti che richiederà la partita iva e i documenti del venditore necessari per aprire un profilo veditore. |
| **Exceptions**       | 5.a Se l’username è gia in uso il sistema da un errore. Il caso d’uso riparte dal punto 3                                                                                                         |

### **Use case 2: Login**

| **Actors involved**  | Utente registrato, venditore                                                                                |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’username dell’utente è registrato sul sistema                                                             |
| **Post condition**   | L’utente ha accesso al sistema                                                                              |
| **Nominal scenario** | 1. L’utente accede al sito                                                                                  |
|                      | 2. L’utente clicca sul pulsante del login                                                                   |
|                      | 3. L’utente inserisce username e password e clicca sul pulsante login                                       |
|                      | 4. Il sistema controlla i dati inseriti                                                                     |
|                      | 5. Se la coppia username-password è corretta l’utente viene reindirizzato nella home page                   |
| **Variants**         | 5.1 Se l’utente non stava visionando una pagina viene reindirizzato alla home page                          |
| **Exceptions**       | 4.a Se la coppia username e password non è corretta il sistema da errore. Il caso d’uso riparte dal punto 3 |

**Scenario 2.1 : utente venditore**

| **Scenario 2.1**     | Utente venditore                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha come ruolo venditore                                                          |
| **Post condition**   | L’utente ha accesso al sistema come venditore                                             |
| **Nominal scenario** | 1. Il venditore accede al sito                                                            |
|                      | 2. Il venditore clicca sul pulsante del login                                             |
|                      | 3. Il venditore inserisce username e password e clicca sul pulsante login                 |
|                      | 4. Il sistema controlla che i dati inseriti siano corretti                                |
|                      | 5. Se la coppia username-password è corretta l’utente viene reindirizzato nella home page |
| **Variants**         |                                                                                           |
| **Exceptions**       |                                                                                           |

### **Use case 3: Logout**

| **Actors involved**  | Utente registrato, venditore                                           |
| -------------------- | ---------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato il login                                        |
| **Post condition**   | L’utente è disconnesso dal sito                                        |
| **Nominal scenario** | 1. L’utente clicca sul pulsante di logout                              |
|                      | 2. Il sistema processa il logout e reindirizza l’utente alla home page |
| **Variants**         |                                                                        |
| **Exceptions**       | 2.a Se il sistema registra errori lo usecase riparte dal punto 1       |

### **Use case 4: Visualizzazione informazioni utente**

| **Actors involved**  | Utente loggato, venditore                                                                                   |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato il login                                                                             |
| **Post condition**   | L’utente visualizza delle informazioni sugli utenti                                                         |
| **Nominal scenario** | 1. L’utente clicca sul pulsante account                                                                     |
|                      | 2. Il sistema reindirizza l’utente sulla sua pagina account dove puo vedere le informazioni sul suo profilo |
| **Variants**         |                                                                                                             |
| **Exceptions**       | 2.a Se il sistema registra un errore l’use case riparte dal punto 1                                         |

**Scenario 4.1 : Visualizzazione informazioni di tutti gli utenti.**

| **Scenario 4.1**     | Visualizzazione informazioni di tutti gli utenti          |
| -------------------- | --------------------------------------------------------- |
| **Precondition**     | Il tecnico ha effettuato l'accesso al sito.               |
| **Post condition**   | Il tecnico visualizza le informazioni di tutti gli utenti |
| **Nominal scenario** | 1. Il tecnico clicca sul pulsante Help                    |
|                      | 2. Il sistema reindirizza il tecnico sulla pagina Help    |
|                      | 3. Il tecnico clicca il pulsante Return the list users    |
|                      | 4. Il tecnico visualizza la lista di tutti gli utenti     |
| **Variants**         |                                                           |
| **Exceptions**       |                                                           |

**Scenario 4.2 : Visualizzazione informazioni di tutti gli utenti con uno specifico ruolo.**

| **Scenario 4.2**     | Visualizzazione informazioni di tutti gli utenti con ruolo specifico                               |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| **Precondition**     | Il tecnico ha effettuato l'accesso al sito.                                                        |
| **Post condition**   | Il tecnico visualizza le informazioni di tutti gli utenti con uno specifico ruolo                  |
| **Nominal scenario** | 1. Il tecnico clicca sul pulsante Help                                                             |
|                      | 2. Il sistema reindirizza il tecnico sulla pagina Help                                             |
|                      | 3. Il tecnico clicca sul pulsante Return the list of all users with a specific role                |
|                      | 4. Il tecnico seleziona il ruolo di cui vuole vedere gli utenti e clicca il pulsante per conferma. |
|                      | 5. Il sistema visualizza un elenco di utenti che hanno il ruolo selezionato.                       |
| **Variants**         |                                                                                                    |
| **Exceptions**       |                                                                                                    |

**Scenario 4.3 : Visualizzazione informazioni di un utente specifico.**

| **Scenario 4.3**     | Visualizzazione informazioni di un utente specifico                                                                     |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Precondition**     | Il tecnico ha effettuato l'accesso al sito.                                                                             |
| **Post condition**   | Il tecnico visualizza le informazioni di un utente specifico                                                            |
| **Nominal scenario** | 1. Il tecnico clicca sul pulsante Help                                                                                  |
|                      | 2. Il sistema reindirizza il tecnico sulla pagina Help                                                                  |
|                      | 3. Il tecnico clicca sul pulsante Return a single user with a specific username.                                        |
|                      | 4. Il tecnico vede un popup e inserisce l’username dell’utente di cui vedere le informazioni e conferma con il pulsante |
|                      | 5. Se l’utente esiste ne vengono mostrate le informazioni                                                               |
| **Variants**         |                                                                                                                         |
| **Exceptions**       | 5.a Se l’utente non esiste il sistema ritorna un errore                                                                 |

### **Use case 5: Cancellazione utenti**

| **Actors involved**  | Tecnico                                                                                                |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| **Precondition**     | L’username dell’utente da cancellare è registrato sul sistema                                          |
| **Post condition**   | L’username dell’utente da cancellare non è registrato sul sistema                                      |
| **Nominal scenario** | 1. Il tecnico clicca sul pulsante Help                                                                 |
|                      | 2. Il sistema reindirizza il tecnico nella pagina Help                                                 |
|                      | 3. Il tecnico clicca sul pulsante Return a single user with a specific username                        |
|                      | 4. Il tecnico vede un popup e inserisce l’username dell’utente da eliminare e conferma con il pulsante |
|                      | 5. L’account specificato se esiste viene cancellato                                                    |
| **Variants**         | nessuna                                                                                                |
| **Exceptions**       | 4.a Se l’username non esiste il sistema da un errore. Il caso d’uso riparte dal punto 2                |

**Scenario 5.1 : Cancellazione di tutti i profili dal database**

| **Scenario 5.1**     | Cancellazione di tutti i profili dal database                                |
| -------------------- | ---------------------------------------------------------------------------- |
| **Precondition**     | Gli username degli utente sono registrati sul sistema                        |
| **Post condition**   | GLi username degli utenti non sono più registrati sul sistema                |
| **Nominal scenario** | 1. Il tecnico clicca sul pulsante account                                    |
|                      | 2. Il sistema reindirizza il tecnico nella pagina account                    |
|                      | 3. Il tecnico clicca il pulsante per cancellare tutti i profili dal database |
|                      | 4. Gli account vengono eliminati                                             |
| **Variants**         |                                                                              |
| **Exceptions**       | Se il sistema registra un errore lo use case riparte dal passo 2             |

### **Use case 6: Navigazione e-shop**

| **Actors involved**  | Utente registrato o non registrato, venditore                                                |
| -------------------- | -------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato l'accesso                                                             |
| **Post condition**   | nessuna                                                                                      |
| **Nominal scenario** | 1. L’utente accede al sito                                                                   |
|                      | 2. L’utente puo cliccare sui prodotti per vedere i dettagli del prodotto e il loro prezzo    |
| **Variants**         | L’utente puo fruire dei filtri per visualizzare solo alcuni modelli o categorie di prodotti. |
| **Exceptions**       | Se il sistema riscontra degli errori il caso uso riparte dal punto 2                         |

### **Use case 7: Creazione di un nuovo prodotto**

| **Actors involved**  | Utente venditore                                                                                                      |
| -------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha fatto il login come venditore                                                                             |
| **Post condition**   | È stato creato un prodotto                                                                                            |
| **Nominal scenario** | 1. Il venditore clicca sul pulsante account                                                                           |
|                      | 2. Il sistema carica la pagina dell’account                                                                           |
|                      | 3. Il venditore clicca su Manage Products                                                                             |
|                      | 4. Il venditore clicca sul pulsante +ADD per creare un nuovo prodotto                                                 |
|                      | 5. Il venditore inserisce le informazioni per la creazione del prodotto, le immagini e sceglie l'immagine di default. |
|                      | 6. Il venditore clicca il pulsante per creare il prodotto                                                             |
| **Variants**         | nessuna                                                                                                               |
| **Exceptions**       | 4.a Se alcuni campi non sono compilati il sistema da errore. Il caso d uso riparte dal punto 3.                       |
|                      | 5.a Se il sistema riscontra un errore nella creazione del prodotto il caso d’uso riparte dal punto 3                  |

### **Use case 8: Ricerca di un prodotto con il codice**

| **Scenario 8.1** | Ricerca di un prodotto con solo il codice |
| **Actors involved** | Venditore |
| -------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Precondition** | - |
| **Post condition** | nessuna |
| **Nominal scenario** | 1. L’utente inserisce il nome del prodotto nella barra di ricerca |
| | 2. Il sistema clicca il tasto per la ricerca |
| | 3. Il sistema ritorna il prodotto che rispetta la descrizione |
| **Variants** | |
| **Exceptions** | 4.a Se non esiste un prodotto con il codice inserito il sistema da errore. Il caso d uso riparte dal punto 1. |

### **Use case 9: Cancellazione di un prodotto**

| **Scenario 9**       | Il venditore cancella un prodotto che ha messo in vendita                                                   |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Precondition**     | Il venditore ha effettuato l'accesso                                                                        |
| **Post condition**   | Il venditore ha cancellato tutti i prodotti dal DB                                                          |
| **Nominal scenario** | 1. Il venditore clicca sul pulsante account                                                                 |
|                      | 2. Il sistema carica la pagina dell’account                                                                 |
|                      | 3. Il venditore clicca su manage products                                                                   |
|                      | 4. Il venditore clicca sul pulsante per cancellazione un nuovo prodotto sulla riga del prodotto selezionato |
|                      | 5. Il venditore conferma e clicca il pulsante per cancellare il prodotto                                    |
| **Variants**         |                                                                                                             |
| **Exceptions**       | Se il sistema riscontra un errore il caso d’uso riparte dal punto 2                                         |

**Scenario 9.1: Il venditore cancella un prodotto che ha messo in vendita**

| **Actors involved**  | Tecnico                                                                                  |
| -------------------- | ---------------------------------------------------------------------------------------- |
| **Precondition**     | Il tecnico ha effettuato l'accesso come venditore                                        |
| **Post condition**   | Il tecnico ha cancellato un prodotto                                                     |
| **Nominal scenario** | 1. Il tecnico clicca sul pulsante account                                                |
|                      | 2. Il sistema carica la pagina dell’account                                              |
|                      | 3. Il tecnico clicca sul pulsante per cancellazione un nuovo prodotto                    |
|                      | 4. Il tecnico inserisce le informazioni per la cancellazione del prodotto.               |
|                      | 5. Il tecnico clicca il pulsante per cancellare il prodotto                              |
| **Variants**         |                                                                                          |
| **Exceptions**       | 4.a Se il prodotto non esiste il sistema da un errore. Il caso d’uso riparte dal punto 3 |

**Scenario 9.2: L’utente cancella tutti i prodotti dal DB (solo test)**

| **Scenario 9.2**     | Il tecnico cancella tutti i prodotti dal DB                         |
| -------------------- | ------------------------------------------------------------------- |
| **Actors involved**  | Tecnico                                                             |
| **Precondition**     | Il tecnico ha effettuato l'accesso                                  |
| **Post condition**   | Il tecnico ha cancellato tutti i prodotti dal DB                    |
| **Nominal scenario** | 1. Il tecnico clicca sul pulsante account                           |
|                      | 2. Il sistema carica la pagina dell’account                         |
|                      | 3. Il tecnico clicca sul pulsante per cancellare tutti i prodotti   |
|                      | 4. Tutti i prodotti vengono cancellati dal sistema                  |
| **Variants**         |                                                                     |
| **Exceptions**       | Se il sistema riscontra un errore il caso d’uso riparte dal punto 2 |

### **Use case 10: Vendita di un prodotto**

| **Actors involved**  | Utente venditore                                                                                                                              |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente venditore ha effettuato l'accesso                                                                                                    |
| **Post condition**   | -                                                                                                                                             |
| **Nominal scenario** | 1. Il venditore clicca sul account                                                                                                            |
|                      | 2. Il venditore clicca su manage products                                                                                                     |
|                      | 3. Il venditore clicca sul pulsante con la penna per evidenziare il prodotto come venduto                                                     |
|                      | 4. Il venditore inserisce la data di vendita e conferma                                                                                       |
|                      | 5. Il sistema registra il prodotto come venduto.                                                                                              |
| **Variants**         | nessuna                                                                                                                                       |
| **Exceptions**       | 4.a Se il codice inserito non è presente il sistema ritorna un errore. Il caso d’uso riparte dal punto 3.                                     |
|                      | 4.b Se la data di vendita inserita è dopo il giorno corrente il sistema ritorna un errore. Il caso d’uso riparte dal punto 3.                 |
|                      | 4.c Se la data di vendita inserita è prima del giorno di arrivo del prodotto il sistema ritorna un errore. Il caso d’uso riparte dal punto 3. |
|                      | 4.d Se il prodotto era già venduto il sistema ritorna un errore. Il caso d’uso riparte dal punto 1.                                           |

### **Use case 11: Visione dei prodotti** 

**Scenario 11.1**

| **Actors involved**   | Utente registrato e non registrato, venditore                       |
| :-------------------- | :------------------------------------------------------------------ |
| **Precondition**      | -                                                                   |
| **Post condition**    | nessuna                                                             |
| **Nominal scenario**  | 1. Utente generico entra sul sito e puo vedere ogni prodotto        |
| **Variants**          | nessuna                                                             |
| **Exceptions**        | Se il sistema registra un errore il caso d’uso riparte dal punto 1  |

**Scenario 11.2**

| **Actors involved**   | Utente                                                                                   |
| :-------------------- | :--------------------------------------------------------------------------------------- |
| **Precondition**      | -                                                                                        |
| **Post condition**    | nessuna                                                                                  |
| **Nominal scenario**  | 1. Utente generico clicca sul pulsante “categorie”                                       |
|                       | 2. L' utente fa click sul pulsante della categoria che vuole cercare                     |
|                       | 3. Il sistema ricarica la pagina e fa visionare l’opzione filtrata e scelta dall’utente  |
| **Variants**          | nessuna                                                                                  |
| **Exceptions**        | Se il sistema registra un errore il caso d’uso riparte dal punto 1                       |

**Scenario 11.3**

| **Actors involved**   | Utente                                                                                   |
| :-------------------- | :--------------------------------------------------------------------------------------- |
| **Precondition**      |                                                                                          |
| **Post condition**    | nessuna                                                                                  |
| **Nominal scenario**  | 1. Utente generico accede al sito e clicca sul pulsante "modelli"                        |
|                       | 2. Click sul pulsante del modello che vuole cercare                                      |
|                       | 3. Il sistema ricarica la pagina e fa visionare l’opzione filtrata e scelta dall’utente  |
| **Variants**          | nessuna                                                                                  |
| **Exceptions**        | Se il sistema registra un errore il caso d’uso riparte dal punto 1                       |

### **Use case 12: Aggiunta prodotti in numero** 

| **Actors involved**   | Utente registrato come venditore                                                                                                     |
| :-------------------- | :----------------------------------------------------------------------------------------------------------------------------------- |
| **Precondition**      | Il venditore deve aver effettuato il login                                                                                           |
| **Post condition**    | I prodotti vengono aggiunti e registrati dal sistema                                                                                 |
| **Nominal scenario**  | 1. Il venditore clicca sul pulsante account                                                                                          |
|                       | 2. Il venditore clicca su manage products                                                                                            |
|                       | 3. Il venditore clicca sul pulsante +SET per aggiungere un set di prodotti                                                           |
|                       | 4. Il venditore inserisce le informazione del prodotto e la relativa quantità, inserisce le immagini e sceglie l'immagine di default |
|                       | 5. Il sistema aggiorna e conclude la modifica                                                                                        |
| **Variants**          | nessuna                                                                                                                              |
| **Exceptions**        | Se qualche operazione non è stata effettuata con successo, il sistema da errore. Il caso d uso riparte dal punto 2                   |

### **Use case 13: Gestione carrello** 

| **Actors involved**   | Utente registrato e venditore                                                                 |
| :-------------------- | :-------------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                             |
| **Post condition**    | nessuna                                                                                       |
| **Nominal scenario**  | 1. L’utente clicca sul suo carrello per vedere i prodotti inseriti                            |
| **Variants**          | Se l’utente desidera, può modificare il numero dei prodotti nel carrello e salvarlo per dopo  |
| **Exceptions**        | nessuna                                                                                       |

### **Use case 14: Aggiunta prodotti carrello** 

| **Actors involved**   | Utente registrato e venditore                                                          |
| :-------------------- | :------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                      |
| **Post condition**    | Il carrello viene aggiornato                                                           |
| **Nominal scenario**  | 1. L’utente accede al suo profilo e cerca i prodotti che vuole aggiungere al carrello  |
|                       | 2. Seleziona i prodotti e li aggiunge al carrello                                      |
|                       | 3. Salva il carrello per dopo oppure lo compra                                         |
| **Variants**          |                                                                                        |
| **Exceptions**        | nessuna                                                                                |

### **Use case 15: Rimozione prodotti carrello** 

| **Actors involved**   | Utente registrato e venditore                                      |
| :-------------------- | :----------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                  |
| **Post condition**    | nessuna                                                            |
| **Nominal scenario**  | 1. L’utente clicca sul pulsante carrello                           |
|                       | 2. L’utente seleziona i prodotti che vuole rimuovere dal carrello  |
|                       | 3. Il sistema salva la modifica al carrello                        |
| **Variants**          |                                                                    |
| **Exceptions**        | nessuna                                                            |

**Scenario 15.1 rimozione prodotti carrello**

| **Actors involved**   | Utente registrato e venditore                                                    |
| :-------------------- | :------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                |
| **Post condition**    | nessuna                                                                          |
| **Nominal scenario**  | 1. L’utente clicca sul pulsante carrello                                         |
|                       | 2. L’utente seleziona il prodotto di cui vuole diminuire il numero nel carrello  |
|                       | 3. L’utente sceglie di quanto diminuire il numero di prodotti                    |
|                       | 4. Il sistema salva la modifica al carrello                                      |
| **Variants**          | nessuna                                                                          |
| **Exceptions**        | nessuna                                                                          |

**Scenario 15.2 rimozione intero carrello**

| **Actors involved**   | Utente registrato e venditore                                   |
| :-------------------- | :-------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                               |
| **Post condition**    | nessuna                                                         |
| **Nominal scenario**  | 1. L’utente clicca sul pulsante carrello                        |
|                       | 2. L’utente clicca il pulsante per eliminare l intero carrello  |
|                       | 3. L’utente conferma l’eliminazione dell intero carrello        |
|                       | 4. Il sistema salva la modifica al carrello                     |
| **Variants**          | nessuna                                                         |
| **Exceptions**        | nessuna                                                         |

### **Use case 16: Cancellazione dei carrelli** 

| **Actors involved**   | Tenico                                                                                                     |
| :-------------------- | :--------------------------------------------------------------------------------------------------------- |
| **Precondition**      | 1. Il tecnico deve effettuare il login                                                                     |
| **Post condition**    | Tutti i carrelli vengono eliminati                                                                         |
| **Nominal scenario**  | 1. Il tecnico accede al suo profilo e seleziona il carrello                                                |
|                       | 2. Il tecnico preme il pulsante per cancellare tutto il contenuto di tutti i carrelli di tutti gli utenti  |
|                       | 3. Il sistema registra l’operazione di test                                                                |
| **Variants**          | nessuna                                                                                                    |
| **Exceptions**        | Se il sistema registra un errore il caso d uso riparte dal punto 2                                         |

### **Use case 17: Acquisto prodotti** 

| **Actors involved**   | Utente registrato e venditore                                                                                                   |
| :-------------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| **Precondition**      | L'utente deve effettuare il login                                                                                               |
| **Post condition**    | L’utente acquista dei prodotti, il carrello viene svuotato e il venditore deve successivamente confermare l’ordine.             |
| **Nominal scenario**  | 1. L’utente clicca sul pulsante carrello                                                                                        |
|                       | 2. L'utente clicca sul pulsante “checkout”                                                                                      |
|                       | 3. Il sistema reindirizza l'utente sulla pagina di pagamento e spedizione                                                       |
|                       | 4. L'utente inserisce le informazioni di spedizione e sceglie l'opzione di pagamento Satispay o Paypal                          |
|                       | 5. Il sistema reinderizza l'utente sulla pagina di pagamento esterna                                                            |
|                       | 6. Dopo che l'utente ha effettuato il pagamento viene di nuovo reindirizzato sul sito ezelectronics e viene confermato l'ordine |
| **Variants**          | nessuna                                                                                                                         |
| **Exceptions**        | nessuna                                                                                                                         |

### **Use case 18: Storico acquisti** 

| **Actors involved**   | Utente registrato e venditore                                                                            |
| :-------------------- | :------------------------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                                        |
| **Post condition**    | nessuna                                                                                                  |
| **Nominal scenario**  | 1. L'utente accede al suo profilo e clicca su “orders history” per visualizzare l’elenco degli acquisti  |
| **Variants**          | nessuna                                                                                                  |
| **Exceptions**        | nessuna                                                                                                  |

### **Use case 19: Visualizzazione home page**

| **Actors involved**   | Utente registrato, non registrato, venditore                                                        |
| :-------------------- | :-------------------------------------------------------------------------------------------------- |
| **Precondition**      |                                                                                                     |
| **Post condition**    | nessuna                                                                                             |
| **Nominal scenario**  | 1. L'utente viene reindirizzato nella home page e visualizza i prodotti che il sistema gli propone  |
| **Variants**          | nessuna                                                                                             |
| **Exceptions**        | nessuna                                                                                             |

### **Use case 20: Modifica prodotti in vendita**

| **Actors involved**   | Venditore                                                                                      |
| :-------------------- | :--------------------------------------------------------------------------------------------- |
| **Precondition**      | Il venditore deve fare accesso alla piattaforma                                                |
| **Post condition**    | Viene modificato un prodotto del venditore                                                     |
| **Nominal scenario**  | Il venditore seleziona un prodotto e ne modifica i campi oppure aggiunge immagini.             |
| **Nominal scenario**  | 1. Il venditore clicca sul pulsante Account                                                    |
|                       | 2. Il venditore clicca su Manage Products                                                      |
|                       | 3. Il venditore clicca sul pulsante con la penna per aggiungere un prezzo scontato al prodotto |
|                       | 4. Il venditore inserisce il nuovo prezzo di saldo e conferma                                  |
| **Variants**          | Il venditore può rimuovere o sostituire le immagini esistenti.                                 |
| **Exceptions**        | nessuna                                                                                        |

### **Use case 21: Lista dei desideri**

| **Actors involved**   | Utente registrato,Venditore                                           |
| :-------------------- | :-------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                     |
| **Post condition**    | Aggiunto un prodotto nella lista dei deisderi                         |
| **Nominal scenario**  | 1. Un cliente apre la scheda di un prodotto                           |
|                       | 2. Il cliente preme il tasto per aggiungere alla lista dei desideri   |
|                       | 3. Il sistema registra l’aggiunta                                     |
| **Variants**          |                                                                       |
| **Exceptions**        | nessuna                                                               |

### **Use case 21.1: Spostamento prodotto da lista dei desideri a carrello**

| **Actors involved**   | Utente registrato,Venditore                                                                     |
| :-------------------- | :---------------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                               |
| **Post condition**    | Spostato un prodotto della lista dei deisderi nel carrello                                      |
| **Nominal scenario**  | 1. Un cliente apre la sua sezione account                                                       |
|                       | 2. Il cliente clicca sul pulsante per modificare la lista dei desideri                          |
|                       | 3. IL’utente clicca sul pulsante per spostare un prodotto dalla lista dei desideri nel carrello |
|                       | 4. Il sistema registra lo spostamento                                                           |
| **Variants**          |                                                                                                 |
| **Exceptions**        | nessuna                                                                                         |

### **Use case 21.2: Rimozione prodotto dalla lista dei desideri**

| **Actors involved**   | Utente registrato,Venditore                                                          |
| :-------------------- | :----------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                    |
| **Post condition**    | È stato rimosso un prodotto dalla lista dei desideri dell utente                     |
| **Nominal scenario**  | 1. Un cliente apre la sua sezione account                                            |
|                       | 2. Il cliente clicca sul pulsante per modificare la lista dei desideri               |
|                       | 3. L’utente clicca sul pulsante per rimuovere un prodotto dalla lista dei desideri   |
|                       | 4. Il sistema registra la rimozione                                                  |
| **Variants**          | Se non ci sono prodotti nella wishlist non è possibile rimuoverne                    |
| **Exceptions**        | Se il sistema registra un errore il caso d uso riparte dal punto 2                   |

### **Use case 22: Pubblicità sul sito**

| **Actors involved**   | Utente non registrato, Utente registrato, Venditore                                                               |
| :-------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente accede al sito                                                                                           |
| **Post condition**    | nessuna                                                                                                           |
| **Nominal scenario**  | 1. L'utente naviga il sito e può incontrare pubblicità.                                                           |
|                       | 2. L'utente clicca una pubblicità e viene reinderizzato su un sito esterno                                        |
| **Variants**          | Le pubblicità possono essere visualizzate in varie posizioni strategiche come la home page o pagine di categoria. |
| **Exceptions**        | nessuna                                                                                                           |

### **Use case 23: Inserimento recensioni**

| **Actors involved**   | Utente registrato,Venditore                                                                                                             |
| :-------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                                                                       |
| **Post condition**    | E' stata ggiunta una nuova recensione per un prodotto                                                                                   |
| **Nominal scenario**  | 1. L’utente apre la pagina del prodotto che vuole recensire                                                                             |
|                       | 2. L’utente clicca sul pulsante check reviews                                                                                           |
|                       | 3. L’utente riempie i campi nella sezione submit your review e preme il pulsante per aggiungere la recensione.                          |
| **Variants**          |                                                                                                                                         |
| **Exceptions**        | Se il prodotto non compare nello storico acquisti del cliente il caso d’uso riparte dal punto 1. Il cliente viene avvertito dell’errore |

### **Use case 23.1: Visualizzazione recensioni**

| **Actors involved**   | Utente (anche non registrato)                                                                                |
| :-------------------- | :----------------------------------------------------------------------------------------------------------- |
| **Precondition**      | L’utente sta visualizzando un prodotto                                                                       |
| **Post condition**    | nessuna                                                                                                      |
| **Nominal scenario**  | 1. L'utente clicca sul pulsante check reviews                                                                |
|                       | 2. L'utente può visualizzare le recensioni fatte dagli altri utenti per il modello del prodotto visualizzato |
| **Variants**          | nessuna                                                                                                      |
| **Exceptions**        | nessuna                                                                                                      |

### **Use case 24: Filtri di ricerca e ordinamento**

| **Actors involved**   | Utente (anche non registrato)                                                                                                  |
| :-------------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| **Precondition**      | L’utente accede al sito                                                                                                        |
| **Post condition**    | nessuna                                                                                                                        |
| **Nominal scenario**  | 1. L'utente cerca un prodotto nel sito                                                                                         |
|                       | 2. L'utente può ordinare per prezzo crescente e decrescente oltre che per Best Match sul modello nel menù a tendina Sort by:   |
|                       | 3. L'utente clicca su Filters e seleziona i filtri che desidere applicare alla ricerca e conferma con il pulsante Show Results |
| **Variants**          | nessuna                                                                                                                        |
| **Exceptions**        | nessuna                                                                                                                        |

# Glossary

- Carrello: carrello della spesa per ogni utente registrato. In esso vengono inseriti i prodotti che gli utenti sono interessati ad acquistare.

- Categoria: Raggruppamento di prodotti simili o dello stesso genere, secondo caratteristiche di classificazione.

- CEO: Chief Executive Officer. È il proprietario del sistema e responsabile del suo intero sviluppo.

- Conferma dell'acquisto: Processo mediante il quale il gestore conferma che un cliente ha acquistato un prodotto.

- Cronologia degli acquisti: Sezione del sito web dove i clienti possono visualizzare il loro storico degli acquisti precedenti.

- Manager: proprietario di un negozio che intende vendere i suoi prodotti sul sito web. Viene caratterizato come un utente specializzato.

- Messaggio di errore: Comunicazione visualizzata all'utente quando il sistema riconosce un errore avvenuto.

- Prodotto: un prodotto disponibile per l'acquisto presente sul sito web.

- Profilo del cliente: Sezione del sito web dove sono contenute le informazioni personali e i dati relativi al cliente registrato sul sistema

- Sito web dedicato: Piattaforma online attraverso la quale i clienti possono accedere ai prodotti disponibili, visualizzare le descrizioni e completare gli acquisti.

- Tecnici del sistema: si occupano di assicurare l’integrità e il corretto funzionamento del sistema.

- Utente: rappresenta gli utenti (registrati e non registrati).

- Venditore: Utente che vende prodotti tramite il sito web.

### Class Diagram

![Class Diagram](DiagramsV2/ClassDiagramV2.svg)

# System Design

![System design](DiagramsV2/SystemDesignV2.svg)

# Deployment Diagram

![Deployment diagram](DiagramsV2/DeploymentDiagramV2.svg)
