# Requirements Document - current EZElectronics

Date:

Version: V1 - description of EZElectronics in CURRENT form (as received by teachers)

| Version number | Change |
| :------------: | :----: |
|    20240504    |        |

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
- [Glossary](#glossary)
  - [Class diagram](#class-diagram)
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

![Context diagram](DiagramsV1/ContextDiagramV1.svg)

## Interfaces

|            Actor            | Physical Interface  |              Logical Interface               |
| :-------------------------: | :-----------------: | :------------------------------------------: |
|           Utenti            |         pc          |           gui (mostra i prodotti )           |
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

|   ID   |                                                      Description                                                      |
| :----: | :-------------------------------------------------------------------------------------------------------------------: |
|        |                                                     Registrazione                                                     |
|  FR1   |                              Gli utenti possono registrarsi come acquirenti e venditori                               |
| FR1.1  |          Gli utenti sono identificati da username e password, e possiedono un nome, un cognome ed uno ruolo           |
|        |                                                    Autenticazione                                                     |
|  FR2   |                            Gli utenti possono fare il login inserendo username e password                             |
| FR2.1  | Gli utenti che hanno effettuato l'accesso come venditori avranno accesso ad una sezione per la gestione delle vendite |
|        |                                                        Logout                                                         |
|  FR3   |                           Gli utenti che hanno effettuato l'accesso possono fare il logout                            |
|        |                                          Visualizzazione informazioni utenti                                          |
|  FR4   |                Gli utenti che hanno effettuato l'accesso possono vedere informazioni sul loro profilo                 |
| FR4.1  |                               Un utente può vedere le informazioni di tutti gli utenti                                |
| FR4.2  |                   Un utente può vedere le informazioni di tutti gli utenti con uno specifico ruolo                    |
| FR4.3  |                           Un utente può vedere un utente specifico usando il suo username '                           |
|        |                                                 Cancellazione utenti                                                  |
|  FR5   |                                   Un utente può cancellare un profilo dal database                                    |
| FR5.1  |                           Un utente può cancellare tutti i profili dal database (solo test)                           |
|        |                                                  Navigazione e-shop                                                   |
|  FR6   |    Gli utenti che hanno effettuato l'accesso possono navigare sul sito e visualizzare i prodotti e il loro prezzo     |
|        |                                            Creazione di un nuovo prodotto                                             |
|  FR7   |                                       Un venditore può creare un nuovo prodotto                                       |
| FR7.1  |       Un prodotto è identificato da un codice e possiede prezzo di vendita, categoria, dettagli, data di arrivo       |
|        |                                                  Cercare un prodotto                                                  |
|  FR8   |                                 Un utente può cercare un prodotto partendo dal codice                                 |
|        |                                             Cancellazione di un prodotto                                              |
|  FR9   |                             Un utente può cancellare tutti i prodotti dal DB (solo test)                              |
| FR9.1  |                                 Un utente può cancellare un prodotto specifico dal DB                                 |
|        |                                                Vendita di un prodotto                                                 |
|  FR10  |                                Un utente manager può segnare un prodotto come venduto                                 |
|        |                                                 Visione dei prodotti                                                  |
|  FR11  |                                    Un utente può vedere tutti i prodotti del sito                                     |
| FR11.1 |                           Un utente può vedere tutti i prodotti di una specifica categoria                            |
| FR11.2 |                             Un utente può vedere tutti i prodotti di un modello specifico                             |
|        |                                                   Aggiunta prodotti                                                   |
|  FR12  | Un venditore può modificare il numero di prodotti di un modello specifico che ha a disposizione e pronti alla vendita |
|        |                                                   Gestione carrello                                                   |
|  FR13  |                      Un utente che ha effettuato l'accesso possiede e può vedere il suo carrello                      |
|        |                                           Aggiunta di prodotti nel carrello                                           |
|  FR14  |            Un utente che ha effettuato l'accesso può aggiungere o rimuovere prodotti dal proprio carrello             |
|        |                                          Rimozione di prodotti dal carrello                                           |
|  FR15  |                 Un utente che ha effettuato l'accesso può svuotare completamente il proprio carrello                  |
|        |                                              Cancellaizone dei carrelli                                               |
|  FR16  |                       Un utente può cancellare tutti i carrelli di tutti gli utenti (solo test)                       |
|        |                                                   Acquisto prodotti                                                   |
|  FR17  |   Un utente che ha effettuato l'accesso può comprare e quindi pagare tutti i prodotti presenti nel proprio carrello   |
|        |                                                   Storico acquisti                                                    |
|  FR18  |                       Un utente che ha effettuato l'accesso può vedere il suo storico acquisti                        |
|        |                                               Visualizzazione home page                                               |
|  FR19  |                            L'utente che ha effettuato l'accesso può navigare la home page                             |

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
|  FR2   |                       |         X         |        X         |   X    |
| FR2.1  |                       |                   |        X         |   X    |
|  FR3   |                       |         X         |        X         |   X    |
|  FR4   |                       |         X         |        X         |   X    |
| FR4.1  |                       |         X         |        X         |   X    |
| FR4.2  |                       |         X         |        X         |   X    |
| FR4.3  |                       |         X         |        X         |   X    |
|  FR5   |           X           |         X         |        X         |   X    |
| FR5.1  |           X           |         X         |        X         |   X    |
|  FR6   |                       |         X         |        X         |   X    |
|  FR7   |                       |                   |        X         |   X    |
| FR7.1  |                       |                   |        X         |   X    |
|  FR8   |                       |         X         |        X         |   X    |
|  FR9   |           X           |         X         |        X         |   X    |
| FR9.1  |                       |                   |        X         |   X    |
|  FR10  |                       |                   |        X         |   X    |
|  FR11  |                       |         X         |        X         |   X    |
| FR11.1 |                       |         X         |        X         |   X    |
| FR11.2 |                       |         X         |        X         |   X    |
|  FR12  |                       |                   |        X         |   X    |
|  FR13  |                       |         X         |                  |   X    |
|  FR14  |                       |         X         |                  |   X    |
|  FR15  |                       |         X         |                  |   X    |
|  FR16  |           X           |         X         |        X         |   X    |
|  FR17  |                       |         X         |                  |   X    |
|  FR18  |                       |         X         |                  |   X    |
|  FR19  |                       |         X         |        X         |   X    |

# Use case diagram and use cases

## Use case diagram

![Use case diagram](DiagramsV1/UseCaseDiagramV1.svg)

## Use cases

### **Use case 1: Registrazione**

| **Actors involved**  | Utente non registrato                                                                     |
| -------------------- | ----------------------------------------------------------------------------------------- |
| **Precondition**     | L’username dell’utente non è registrato sul sistema                                       |
| **Post condition**   | L’username dell’utente è registrato sul sistema                                           |
| **Nominal scenario** | 1. L’utente accede al sito                                                                |
|                      | 2. L’utente clicca sul pulsante account per la registrazione                              |
|                      | 3. L’utente clicca sul pulsante Join us Now per la registrazione                          |
|                      | 4. L’utente inserisce i dati nei campi del sistema e clicca il pulsante sign in           |
|                      | 5. Il sistema salva le informazioni                                                       |
|                      | 6. L’utente torna nella schermata di login                                                |
| **Variants**         | nessuna                                                                                   |
| **Exceptions**       | 5.a Se l’username è gia in uso il sistema da un errore. Il caso d’uso riparte dal punto 4 |

### **Use case 2: Login**

| **Actors involved**  | Utente registrato                                                                                           |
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

| **Scenario 2.1**     | Utente venditore                                                                                            |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha come ruolo venditore                                                                            |
| **Post condition**   | L’utente ha accesso al sistema come venditore                                                               |
| **Nominal scenario** | 1. Il venditore accede al sito                                                                              |
|                      | 2. Il venditore clicca sul pulsante del login                                                               |
|                      | 3. Il venditore inserisce username e password e clicca sul pulsante login                                   |
|                      | 4. Il sistema controlla che i dati inseriti siano corretti                                                  |
|                      | 5. Se la coppia username-password è corretta l’utente viene reindirizzato nella home page                   |
| **Variants**         |                                                                                                             |
| **Exceptions**       | 4.a Se la coppia username e password non è corretta il sistema da errore. Il caso d’uso riparte dal punto 3 |

### **Use case 3: Logout**

| **Actors involved**  | Utente registrato                                                      |
| -------------------- | ---------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato il login                                        |
| **Post condition**   | L’utente è disconnesso dal sito                                        |
| **Nominal scenario** | 1. L’utente clicca sul pulsante di logout                              |
|                      | 2. Il sistema processa il logout e reindirizza l’utente alla home page |
| **Variants**         | nessuna                                                                |
| **Exceptions**       | 2.a Se il sistema registra errori lo usecase riparte dal punto 1       |

### **Use case 4: Visualizzazione informazioni utente**

| **Actors involved**  | Utente                                                                                                      |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato il login                                                                             |
| **Post condition**   | L’utente visualizza delle informazioni sugli utenti                                                         |
| **Nominal scenario** | 1. L’utente clicca sul pulsante account                                                                     |
|                      | 2. Il sistema reindirizza l’utente sulla sua pagina account dove puo vedere le informazioni sul suo profilo |
| **Variants**         | nessuna                                                                                                     |
| **Exceptions**       | 2.a Se il sistema registra un errore l’use case riparte dal punto 1                                         |

**Scenario 4.1 : Visualizzazione informazioni di tutti gli utenti.**

| **Scenario 4.1**     | Visualizzazione informazioni di tutti gli utenti        |
| -------------------- | ------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato l'accesso al sito.               |
| **Post condition**   | L’utente visualizza le informazioni di tutti gli utenti |
| **Nominal scenario** | 1. L’utente clicca sul pulsante Help                    |
|                      | 2. Il sistema reindirizza l’utente sulla pagina Help    |
|                      | 3. L'utente clicca il pulsante Return the list users    |
|                      | 4. L'utente visualizza la lista di tutti gli utenti     |
| **Variants**         |                                                         |
| **Exceptions**       |                                                         |

**Scenario 4.2 : Visualizzazione informazioni di tutti gli utenti con uno specifico ruolo.**

| **Scenario 4.2**     | Visualizzazione informazioni di tutti gli utenti con ruolo specifico                             |
| -------------------- | ------------------------------------------------------------------------------------------------ |
| **Precondition**     | L’utente ha effettuato l'accesso al sito.                                                        |
| **Post condition**   | L’utente visualizza le informazioni di tutti gli utenti con uno specifico ruolo                  |
| **Nominal scenario** | 1. L’utente clicca sul pulsante Help                                                             |
|                      | 2. Il sistema reindirizza l’utente sulla pagina Help                                             |
|                      | 3. L’utente clicca sul pulsante Return the list of all users with a specific role                |
|                      | 4. L’utente seleziona il ruolo di cui vuole vedere gli utenti e clicca il pulsante per conferma. |
|                      | 5. Il sistema visualizza un elenco di utenti che hanno il ruolo selezionato.                     |
| **Variants**         |                                                                                                  |
| **Exceptions**       |                                                                                                  |

**Scenario 4.3 : Visualizzazione informazioni di un utente specifico.**

| **Scenario 4.3**     | Visualizzazione informazioni di un utente specifico                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato l'accesso al sito.                                                                             |
| **Post condition**   | L’utente visualizza le informazioni di un utente specifico                                                            |
| **Nominal scenario** | 1. L’utente clicca sul pulsante Help                                                                                  |
|                      | 2. Il sistema reindirizza l’utente sulla pagina Help                                                                  |
|                      | 3. L’utente clicca sul pulsante Return a single user with a specific username.                                        |
|                      | 4. L’utente vede un popup e inserisce l’username dell’utente di cui vedere le informazioni e conferma con il pulsante |
|                      | 5. Se l’utente esiste ne vengono mostrate le informazioni                                                             |
| **Variants**         |                                                                                                                       |
| **Exceptions**       | Se l’utente non esiste il sistema ritorna un errore                                                                   |

### **Use case 5: Cancellazione utenti**

| **Actors involved**  | Utente                                                                                               |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| **Precondition**     | -                                                                                                    |
| **Post condition**   | L’username dell’utente da cancellare non è registrato sul sistema                                    |
| **Nominal scenario** | 1. L’utente clicca sul pulsante Help                                                                 |
|                      | 2. Il sistema reindirizza l’utente nella pagina Help                                                 |
|                      | 3. L’utente clicca sul pulsante Return a single user with a specific username                        |
|                      | 4. L’utente vede un popup e inserisce l’username dell’utente da eliminare e conferma con il pulsante |
|                      | 5. L’account specificato se esiste viene cancellato                                                  |
| **Variants**         | nessuna                                                                                              |
| **Exceptions**       | 4.a Se l’username non esiste il sistema da un errore. Il caso d’uso riparte dal punto 2              |

**Scenario 5.1 : Cancellazione di tutti i profili dal database**

| **Scenario 5.1**     | (solo test)Cancellazione di tutti i profili dal database                   |
| -------------------- | -------------------------------------------------------------------------- |
| **Precondition**     | -                                                                          |
| **Post condition**   | Tutti gli utenti vengono cancellati dal database                           |
| **Nominal scenario** | 1. L’utente clicca sul pulsante account                                    |
|                      | 2. Il sistema reindirizza l’utente nella pagina account                    |
|                      | 3. L’utente clicca il pulsante per cancellare tutti i profili dal database |
|                      | 4. Gli account vengono eliminati                                           |
| **Variants**         |                                                                            |
| **Exceptions**       | Se il sito registra un errore lo use case riparte dal passo 2              |

### **Use case 6: Navigazione e-shop**

| **Actors involved**  | Utente                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato l'accesso                                                             |
| **Post condition**   | nessuna                                                                                      |
| **Nominal scenario** | 1. L’utente accede al sito                                                                   |
|                      | 2. L’utente puo cliccare sui prodotti per vedere i dettagli del prodotto e il loro prezzo    |
| **Variants**         | L’utente puo fruire dei filtri per visualizzare solo alcuni modelli o categorie di prodotti. |
| **Exceptions**       | Se il sistema riscontra degli errori il caso uso riparte dal punto 1                         |

### **Use case 7: Creazione di un nuovo prodotto**

| **Actors involved**  | Utente venditore                                                                                     |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha fatto il login come venditore                                                            |
| **Post condition**   | È stato creato un prodotto                                                                           |
| **Nominal scenario** | 1. L’utente clicca sul pulsante account                                                              |
|                      | 2. Il sistema carica la pagina dell’account                                                          |
|                      | 3. L’utente clicca sul pulsante per creare un nuovo prodotto                                         |
|                      | 4. L’utente inserisce le informazioni per la creazione del prodotto.                                 |
|                      | 5. L’utente clicca il pulsante per creare il prodotto                                                |
| **Variants**         | nessuna                                                                                              |
| **Exceptions**       | 4.a Se alcuni campi non sono compilati il sistema da errore. Il caso d uso riparte dal punto 3.      |
|                      | 5.a Se il sistema riscontra un errore nella creazione del prodotto il caso d’uso riparte dal punto 2 |

### **Use case 8: Ricerca di un prodotto con il codice**

| **Scenario 8.1**     | Ricerca di un prodotto con solo il codice                                                                     |
| -------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha fatto il login                                                                                    |
| **Post condition**   | nessuna                                                                                                       |
| **Nominal scenario** | 1. L’utente inserisce il nome del prodotto nella barra di ricerca                                             |
|                      | 2. Il sistema clicca il tasto per la ricerca                                                                  |
|                      | 3. Il sistema ritorna il prodotto che rispetta la descrizione                                                 |
| **Variants**         |                                                                                                               |
| **Exceptions**       | 4.a Se non esiste un prodotto con il codice inserito il sistema da errore. Il caso d uso riparte dal punto 1. |

### **Use case 9: Cancellazione di un prodotto**

| **Actors involved**  | Utente venditore                                                                         |
| -------------------- | ---------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato l'accesso come venditore                                          |
| **Post condition**   | L’utente ha cancellato un prodotto                                                       |
| **Nominal scenario** | 1. L’utente clicca sul pulsante account                                                  |
|                      | 2. Il sistema carica la pagina dell’account                                              |
|                      | 3. L’utente clicca su manage products                                                    |
|                      | 4. L’utente clicca sul pulsante per cancellazione un nuovo prodotto                      |
|                      | 5. L’utente inserisce le informazioni per la cancellazione del prodotto.                 |
|                      | 6. L’utente clicca il pulsante per cancellare il prodotto                                |
| **Variants**         | (non vedo varianti possibili)                                                            |
| **Exceptions**       | 4.a Se il prodotto non esiste il sistema da un errore. Il caso d’uso riparte dal punto 3 |

**Scenario 9.1: L’utente cancella tutti i prodotti dal DB (solo test)**

| **Scenario 9.1**     | L’utente cancella tutti i prodotti dal DB                           |
| -------------------- | ------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato l'accesso                                    |
| **Post condition**   | L’utente ha cancellato tutti i prodotti dal DB                      |
| **Nominal scenario** | 1. L’utente clicca sul pulsante account                             |
|                      | 2. Il sistema carica la pagina dell’account                         |
|                      | 3. L’utente clicca sul pulsante per cancellare tutti i prodotti     |
|                      | 4. Tutti i prodotti vengono cancellati dal sistema                  |
| **Variants**         |                                                                     |
| **Exceptions**       | Se il sistema riscontra un errore il caso d’uso riparte dal punto 2 |

### **Use case 10: Vendita di un prodotto**

| **Actors involved**  | Utente venditore                                                                                                                              |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Precondition**     | L’utente ha effettuato l'accesso                                                                                                              |
| **Post condition**   | -                                                                                                                                             |
| **Nominal scenario** | 1. L’utente clicca sul account                                                                                                                |
|                      | 2. L’utente clicca su manage products                                                                                                         |
|                      | 3. L’utente clicca su Mark a product as sold                                                                                                  |
|                      | 4. L’utente inserisce il codice del prodotto e la data di vendita                                                                             |
|                      | 5. Il sistema registra il prodotto come venduto.                                                                                              |
| **Variants**         | nessuna                                                                                                                                       |
| **Exceptions**       | 4.a Se il codice inserito non è presente il sistema ritorna un errore. Il caso d’uso riparte dal punto 3.                                     |
|                      | 4.b Se la data di vendita inserita è dopo il giorno corrente il sistema ritorna un errore. Il caso d’uso riparte dal punto 3.                 |
|                      | 4.c Se la data di vendita inserita è prima del giorno di arrivo del prodotto il sistema ritorna un errore. Il caso d’uso riparte dal punto 3. |
|                      | 4.d Se il prodotto era già venduto il sistema ritorna un errore. Il caso d’uso riparte dal punto 1.                                           |

### **Use case 11: Visione dei prodotti** 

**Scenario 11.1**

| **Actors involved**   | Utente registrato                                                   |
| :-------------------- | :------------------------------------------------------------------ |
| **Precondition**      | L’utente ha effettuato l'accesso                                    |
| **Post condition**    | nessuna                                                             |
| **Nominal scenario**  | 1. Utente generico accede al sito e puo vedere ogni prodotto        |
| **Variants**          | nessuna                                                             |
| **Exceptions**        | Se il sistema registra un errore il caso d’uso riparte dal punto 1  |

**Scenario 11.2**

| **Actors involved**   | Utente registrato                                                                        |
| :-------------------- | :--------------------------------------------------------------------------------------- |
| **Precondition**      | L’utente ha effettuato l'accesso                                                         |
| **Post condition**    | nessuna                                                                                  |
| **Nominal scenario**  | 1. Utente generico accede al sito e clicca sul pulsante “categorie”                      |
|                       | 2. Click sul pulsante della categoria che vuole cercare                                  |
|                       | 3. Il sistema ricarica la pagina e fa visionare l’opzione filtrata e scelta dall’utente  |
| **Variants**          | nessuna                                                                                  |
| **Exceptions**        | Se il sistema registra un errore il caso d’uso riparte dal punto 1                       |

**Scenario 11.3**

| **Actors involved**   | Utente registrato                                                                        |
| :-------------------- | :--------------------------------------------------------------------------------------- |
| **Precondition**      | L’utente ha effettuato l'accesso                                                         |
| **Post condition**    | nessuna                                                                                  |
| **Nominal scenario**  | 1. Utente generico accede al sito e clicca sul pulsante "modelli"                        |
|                       | 2. Click sul pulsante del modello che vuole cercare                                      |
|                       | 3. Il sistema ricarica la pagina e fa visionare l’opzione filtrata e scelta dall’utente  |
| **Variants**          | nessuna                                                                                  |
| **Exceptions**        | Se il sistema registra un errore il caso d’uso riparte dal punto 1                       |

### **Use case 12: Aggiunta prodotti in numero** 

| **Actors involved**   | Utente registrato come venditore                                                                                    |
| :-------------------- | :------------------------------------------------------------------------------------------------------------------ |
| **Precondition**      | Il venditore deve aver effettuato il login                                                                          |
| **Post condition**    | I prodotti vengono aggiunti e registrati dal sistema                                                                |
| **Nominal scenario**  | 1. L’utente clicca sul pulsante account                                                                             |
|                       | 2. L’utente clicca su manage products                                                                               |
|                       | 3. L’utente clicca su register a new set of products with the same model                                            |
|                       | 4. L’utente inserisce le informazione del prodotto con la relativa quantità                                         |
|                       |  5. Il sistema aggiorna e conclude la modifica                                                                      |
| **Variants**          | nessuna                                                                                                             |
| **Exceptions**        | Se qualche operazione non è stata effettuata con successo, il sistema da errore. Il caso d uso riparte dal punto 1  |

### **Use case 13: Gestione carrello** 

| **Actors involved**   | Utente registrato                                                                             |
| :-------------------- | :-------------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                             |
| **Post condition**    | nessuna                                                                                       |
| **Nominal scenario**  | 1. L’utente clicca sul suo carrello per vedere i prodotti inseriti                            |
| **Variants**          | Se l’utente desidera, può modificare il numero dei prodotti nel carrello e salvarlo per dopo  |
| **Exceptions**        | nessuna                                                                                       |

### **Use case 14: Aggiunta prodotti carrello** 

| **Actors involved**   | Utente registrato                                                                      |
| :-------------------- | :------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                      |
| **Post condition**    | Il carrello viene aggiornato                                                           |
| **Nominal scenario**  | 1. L’utente accede al suo profilo e cerca i prodotti che vuole aggiungere al carrello  |
|                       | 2. Seleziona i prodotti e li aggiunge al carrello                                      |
|                       | 3. Salva il carrello per dopo oppure lo compra                                         |
| **Variants**          | L’utente può decidere se salvare il carrello per dopo oppure comprare il carrello      |
| **Exceptions**        | nessuna                                                                                |

### **Use case 15: Rimozione prodotti carrello** 

| **Actors involved**   | Utente registrato                                                  |
| :-------------------- | :----------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                  |
| **Post condition**    | nessuna                                                            |
| **Nominal scenario**  | 1. L’utente clicca sul pulsante carrello                           |
|                       | 2. L’utente seleziona i prodotti che vuole rimuovere dal carrello  |
|                       | 3. Il sistema salva la modifica al carrello                        |
| **Variants**          |                                                                    |
| **Exceptions**        | nessuna                                                            |

**Scenario 15.1 rimozione prodotti carrello**

| **Actors involved**   | Utente registrato                                                                |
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

| **Actors involved**   | Utente registrato                                               |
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

| **Actors involved**   | Utente registrato                                                                                                            |
| :-------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| **Precondition**      | 1. L'utente deve effettuare il login                                                                                         |
| **Post condition**    | Tutti i carrelli vengono eliminati                                                                                           |
| **Nominal scenario**  | 1. L’utente accede al suo profilo e seleziona il carrello                                                                    |
|                       | 2. Seleziona tutti i carrelli e preme il pulsante per cancellare tutto il contenuto di tutti i carrelli di tutti gli utenti  |
|                       | 3. Il sistema registra l’operazione di test                                                                                  |
| **Variants**          | nessuna                                                                                                                      |
| **Exceptions**        | Se il sistema registra un errore il caso d uso riparte dal punto 2                                                           |

### **Use case 17: Acquisto prodotti** 

| **Actors involved**   | Utente registrato                                                                                    |
| :-------------------- | :--------------------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                                    |
| **Post condition**    | L’utente acquista dei prodotti, il carrello viene svuotato e il venditore deve confermare l’ordine.  |
| **Nominal scenario**  | 1. L’utente clicca sul pulsante carrello                                                             |
|                       | 2. L'utente clicca sul pulsante “checkout”                                                           |
|                       | 3. Il sistema conferma l’acquisto                                                                    |
| **Variants**          | nessuna                                                                                              |
| **Exceptions**        | nessuna                                                                                              |

### **Use case 18: Storico acquisti** 

| **Actors involved**   | Utente registrato                                                                                        |
| :-------------------- | :------------------------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                                        |
| **Post condition**    | nessuna                                                                                                  |
| **Nominal scenario**  | 1. L'utente accede al suo profilo e clicca su “orders history” per visualizzare l’elenco degli acquisti  |
| **Variants**          | nessuna                                                                                                  |
| **Exceptions**        | nessuna                                                                                                  |

### **Use case 19: Visualizzazione home page**

| **Actors involved**   | Utente registrato                                                                                                      |
| :-------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| **Precondition**      | L'utente deve effettuare il login                                                                                      |
| **Post condition**    | nessuna                                                                                                                |
| **Nominal scenario**  | 1. Dopo il login, l'utente viene reindirizzato nella sua home page e visualizza i prodotti che il sistema gli propone  |
| **Variants**          | nessuna                                                                                                                |
| **Exceptions**        | nessuna                                                                                                                |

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

![Class diagram](DiagramsV1/ClassDiagramV1.svg)

# System Design

![System design](DiagramsV1/SystemDesignV1.svg)

# Deployment Diagram

![Deployment diagram](DiagramsV1/DeploymentDiagramV1.svg)
