# Graphical User Interface Prototype - CURRENT

Authors: Group 09

Date: 04/05/2024

Version: 0.0.4

- [Use case 1: Registrazione](#use-case-1-registrazione)
- [Use case 2: Login](#use-case-2-login)
  - [Scenario 2.1: Login utente venditore](#scenario-21-utente-venditore)
- [Use case 3: Logout](#use-case-3-logout)
- [Use case 4: Visualizzazione informazioni utente](#use-case-4-visualizzazione-informazioni-utente)
  - [Scenario 4.1: Visualizzazione informazioni di tutti gli utenti](#scenario-41-visualizzazione-informazioni-di-tutti-gli-utenti)
  - [Scenario 4.2: Visualizzazione informazioni di tutti gli utenti con uno specifico ruolo](#scenario-42-visualizzazione-informazioni-di-tutti-gli-utenti-con-uno-specifico-ruolo)
  - [Scenario 4.3: Visualizzazione informazioni di un utente specifico](#scenario-43-visualizzazione-informazioni-di-un-utente-specifico)
- [Use case 5: Cancellazione utenti](#use-case-5-cancellazione-utenti)
- [Use case 6: Navigazione e-shop](#use-case-6-navigazione-e-shop)
- [Use case 7: Crezione di un nuovo prodotto](#use-case-7-creazione-di-un-nuovo-prodotto)
- [Use case 8: Ricerca di un prodotto con il codice](#use-case-8-ricerca-di-un-prodotto-con-il-codice)
- [Use case 9: Cancellazione di un prodotto](#use-case-9-cancellazione-di-un-prodotto)
- [Use case 10: Vendita di un prodotto](#use-case-10-vendita-di-un-prodotto)
- [Use case 11: Visione dei prodotti](#use-case-11-visione-dei-prodotti)
  - [Scenario 11.1: Visione tutti i prodotti](#scenario-111-visionare-tutti-i-prodotto)
  - [Scenario 11.2: Visione prodotti per categoria](#scenario-112-visionare-prodotti-per-categoria)
  - [Scenario 11.3: Visione prodotti per modello](#scenario-113-visionare-prodotti-per-modello)
- [Use case 12: Aggiunta prodotti in numero](#use-case-12-aggiunta-prodotti-in-numero)
- [Use case 13: Gestione Carrello](#use-case-13-gestione-carrello)
- [Use case 14: Aggiunta prodotti nel carrello](#use-case-14-aggiunta-prodotti-nel-carrello)
- [Use case 15: Rimozione prodotti dal carrello](#use-case-15-rimozione-prodotti-carrello)
  - [Scenario 15.1: Rimozione di un prodotto](#scenario-151-rimozione-di-un-prodotto)
  - [Scenario 15.2: Modifica quantita prodotti nel carrello](#scenario-152-modifica-quantita-prodotti-carrello)
  - [Scenario 15.3: Rimozione intero carrello](#scenario-153-rimozione-intero-carrello)
- [Use case 17: Acquisto prodotti](#use-case-17-acquisto-prodotti)
- [Use case 18: Gestione pagamenti (storico acquisti)](#use-case-18-gestione-pagamenti-storico-acquisti)
- [Use case 19: Visualizzazione home page](#use-case-19-visualizzazione-home-page)

## Use Case 1: Registrazione

#### L’utente accede al sito

<!-- ![Home img](Images/Home%20no%20login.png) -->

<img src="Images/Home%20no%20login.png" alt="Homenologin img" width="600" >

#### L’utente clicca sul pulsante account (per la registrazione)

<img src="Images/Account%20Login.png" alt="login img" width="600" >

#### L’utente clicca sul pulsante Join us Now per la registrazione

<img src="Images/Account%20Register.png" alt="Register img" width="600" >

#### L’utente inserisce i dati nei campi del sistema e clicca il pulsante sign in, il sistema salva le informazioni, l'utente ritorna alla pagina di login

<img src="Images/Account%20Login.png" alt="login img" width="600" >

#### Se l'username inserito è già stato registrato il sistema ritorna errore

<img src="Images/Account%20Register%20error.png" alt="registererror img" width="600" >

## Use Case 2: Login

#### L'utente accede al sito

<img src="Images/Home%20no%20login.png" alt="Homenologin img" width="600" >

#### L’utente clicca sul pulsante del login, L’utente inserisce username e password e clicca sul pulsante log in

<img src="Images/Account%20Login.png" alt="login img" width="600" >

#### Il sistema controlla i dati inseriti, Se la coppia username–password è corretta l’utente continua a visionare la pagina che visionava in precedenza ma ora come utente loggato.

<img src="Images/Home.png" alt="home img" width="600" >

### Scenario 2.1 Utente venditore

#### Se l'utente loggato corrisponde a un venditore è reindirizzato alla pagina come venditore

<img src="Images/Home%20Manager.png" alt="homemanager img" width="600" >

#### Se i dati inseriti non corrispondono a un account già registrato il sistema ritorna errore

<img src="Images/Account%20Login%20copy.png" alt="loginerror img" width="600" >

## Use Case 3: Logout

#### L'utente clicca Account e accede alla sua area personale

<img src="Images/Account%20Customer.png" alt="accountcustomer img" width="600" >

#### L’utente clicca sul pulsante di logout

<img src="Images/Account%20Customer%20Logout%20confirm.png" alt="accountcustomerlogout img" width="600" >

#### Il sistema processa il logout e reindirizza l’utente alla home

<img src="Images/Home%20no%20login.png" alt="Homenologin img" width="600" >

## Use case 4: Visualizzazione informazioni utente

#### L’utente clicca sul pulsante account

#### Il sistema reindirizza l’utente sulla sua pagina account dove puo vedere le informazioni sul suo profilo

<img src="Images/Account%20Customer.png" alt="accountcustomer img" width="600" >

### Scenario 4.1: Visualizzazione informazioni di tutti gli utenti

#### L’utente clicca sul pulsante Help

<img src="Images/Home%20no%20login.png" alt="Homenologin img" width="600" >
<img src="Images/Help%20with%20search.png" alt="helpsearch img" width="600" >

#### L'utente clicca il pulsante return the list of all users, L'utente visualizza la lista di tutti gli utenti

<img src="Images/Help%20all%20users.png" alt="helpallusers img" width="600" >

### Scenario 4.2: Visualizzazione informazioni di tutti gli utenti con uno specifico ruolo.

#### L’utente clicca sul pulsante Help

<img src="Images/Help%20with%20search.png" alt="helpsearch img" width="600" >

#### L'utente clicca il pulsante return the list of all users with a specific role, L’utente seleziona il ruolo di cui vuole vedere gli utenti e clicca il pulsante per conferma.

<img src="Images/Help%20specific%20role%20popup.png" alt="helpspecificrolepop img" width="600" >

#### Il sistema visualizza un elenco di utenti che hanno il ruolo selezionato.

<img src="Images/Help%20specific%20role.png" alt="helpspecificrole img" width="600" >

### Scenario 4.3: Visualizzazione informazioni di un utente specifico.

#### L’utente clicca sul pulsante Help

<img src="Images/Help%20with%20search.png" alt="helpsearch img" width="600" >

#### L’utente clicca sul pulsante return a single user with a specific username. L’utente vede un popup e inserisce l’username dell’utente di cui vuole vedere le informazioni e conferma con il pulsante

<img src="Images/Help%20single%20user%20popup.png" alt="helpsingleuserpop img" width="600" >

#### Se l’utente esiste ne vengono mostrate le informazioni

<img src="Images/Help%20single%20user.png" alt="helpsingleuser img" width="600" >

#### Se l'utente non esiste viene mostrata una schermata di errore

<img src="Images/Help%20single%20user%20error.png" alt="helpsingleusererr img" width="600" >

## Use case 5: Cancellazione utenti

#### L'utente accede al sito e clicca sul pulsante Help

<img src="Images/Help%20with%20search.png" alt="helpsearch img" width="600" >

#### Il sistema reindirizza l’utente nella pagina Help, L’utente clicca sul pulsante return a single user with a specific username. L’utente vede un popup, inserisce l’username dell’utente da eliminare e conferma con il pulsante

<img src="Images/Help%20delete%20user%20popup.png" alt="helpdeleteuserpop img" width="600" >

#### L’account specificato se esiste viene cancellato

<img src="Images/Help%20delete%20user%20popup%20confirmed.png" alt="helpdeleteuserpopconf img" width="600" >

#### Se l'account non viene trovato viene mostrata una schermata d'errore

<img src="Images/Help%20delete%20user%20popup%20not%20confirmed.png" alt="helpdeleteuserpopnotconf img" width="600" >

## Use case 6: Navigazione e-shop

#### L’utente accede al sito

<img src="Images/Home.png" alt="home img" width="600" >

#### L’utente puo cliccare sui prodotti per vedere i dettagli del prodotto e il loro prezzo

<img src="Images/Product%20information.png" alt="productinfo img" width="600" >

## Use case 7: Creazione di un nuovo prodotto

#### L’utente clicca sul pulsante account, Il sistema carica la pagina dell’account

<img src="Images/Account%20Manager.png" alt="accountcustomer img" width="600" >

#### L'utente clicca Manage Products e accede alla sezione di gestione prodotti

<img src="Images/Account%20Manager%20Products%20Management.png" alt="accoutnmanagerprodmgm img" width="600" >

#### L’utente clicca sul pulsante per creare un nuovo prodotto

<img src="Images/Account%20Manager%20Add%20Product.png" alt="manageraddprod img" width="600" >

#### L’utente inserisce le informazioni per la creazione del prodotto. L’utente clicca il pulsante per creare il prodotto

<img src="Images/Account%20Manager%20Add%20Product%20success.png" alt="manageraddprodsuc" width="600">

#### Se alcuni campi non sono compilati correttamente il sistema ritorna errore

<img src="Images/Account%20Manager%20Add%20Product%20ERROR.png" alt="manageraddproderr" width="600">

## Use case 8: Ricerca di un prodotto con il codice

#### L’utente inserisce il nome del prodotto nella barra di ricerca, e clicca il tasto per la ricerca. Il sistema ricerca il prodotto

<img src="Images/Searched%20something.png" alt="searchedsomething img" width="600">

#### Il sistema ritorna il prodotto che rispetta la descrizione

<img src="Images/Product%20information.png" alt="productinfo img" width="600" >

## Use case 9: Cancellazione di un prodotto

#### L’utente clicca sul pulsante account, Il sistema carica la pagina dell’account

<img src="Images/Account%20Manager.png" alt="accountcustomer img" width="600" >

#### L'utente clicca Manage Products e accede alla sezione di gestione prodotti

<img src="Images/Account%20Manager%20Products%20Management.png" alt="accoutnmanagerprodmgm img" width="600" >

#### L’utente clicca sul pulsante per la cancellazione di un prodotto

<img src="Images/Account%20Manager%20Delete%20Product.png" alt="accountmanagerproddelete img" width="600" >

#### L’utente inserisce le informazioni per la cancellazione del prodotto (code), L’utente clicca il pulsante per cancellare il prodotto

<img src="Images/Account%20Manager%20Delete%20Product%20Success.png" alt="accountmanagerdeletesuccess img" width="600">

## Use case 10: Vendita di un prodotto

#### Il manager clicca sul tasto account e poi manage products

<img src="Images/Account%20Manager%20Products%20Management.png" alt="accoutnmanagerprodmgm img" width="600" >

#### Il manager clicca su mark product as sold e conferma la vendita dei prodotti che i clienti hanno acquistato

<img src="Images/Account%20Manager%20Mark%20Product.png" alt="accountmanagermark img" width="600" >

#### Il sistema registra la vendita dei prodotti e aggiorna lo storico degli utenti

<img src="Images/Account%20Manager%20Mark%20Product%20Success.png" alt="accountmanagermarkpop img" width="600" >

## Use case 11: Visione dei prodotti

### Scenario 11.1 Visionare tutti i prodotti

#### L'utente clicca su Categories

<img src="Images/Home.png" alt="home img" width="600">

#### L'utente clicca su All Products

<img src="Images/Home%20with%20Departments.png" alt="homewithdepartments img" width="600">

#### L'utente può visionare tutti i prodotti

<img src="Images/Products%20all.png" alt="productsall img" width="600">

### Scenario 11.2 Visionare prodotti per categoria

#### Utente loggato accede al sito e clicca sul pulsante Categories

<img src="Images/Home.png" alt="homewithdepartments img" width="600">

#### Utente clicca sul pulsante della categoria che vuole cercare

<img src="Images/Home%20with%20Departments.png" alt="homewithdepartments img" width="600">

#### Il sistema ricarica la pagina e fa visionare l’opzione filtrata e scelta dall’utente

<img src="Images/Search%20by%20category.png" alt="searchbycategory img" width="600">

### Scenario 11.3 Visionare prodotti per modello

#### Utente loggato accede al sito e scrive sulla search bar il modello da cercare

<img src="Images/Home.png" alt="homewithdepartments img" width="600">

#### Il sistema ricarica la pagina e fa visionare i prodotti trovati per quel modello

<img src="Images/Searched%20something.png" alt="searchedsomething img" width="600">

## Use case 12: Aggiunta prodotti in numero

#### L’utente clicca sul pulsante account

<img src="Images/Account%20Manager.png" alt="accountmanager img" width="600">

#### L’utente clicca su manage products

<img src="Images/Account%20Manager%20Products%20Management.png" alt="accountmanagerprodmng img" width="600">

#### L’utente clicca su register a new set of products with the same model

<img src="Images/Account%20Manager%20Add%20Set%20of%20products.png" alt="accountmanageraddset img" width="600">

#### L’utente inserisce i dati del modello che vuole inserire con la quantita. Il sistema aggiorna e conclude la modifica

<img src="Images/Account%20Manager%20Add%20Set%20of%20products%20confirmed.png" alt="accountmanageraddsetconf img" width="600">

#### Se i dati non sono stati scritti corretamente il sistema ritorna errore

<img src="Images/Account%20Manager%20Add%20Set%20of%20products%20ERROR.png" alt="accountmanageraddseterr img" width="600">

## Use case 13: Gestione carrello

#### L'utente clicca sul suo carrello per vedere i prodotti inseriti

<img src="Images/Cart.png" alt="cart img" width="600">

## Use case 14: Aggiunta prodotti nel carrello

#### L’utente cerca i prodotti che vuole aggiungere al carrello

<img src="Images/Home.png" alt="home img" width="600" >

#### Seleziona i prodotti e li aggiunge al carrello, Salva il carrello per dopo oppure lo compra

<img src="Images/Searched%20something.png" alt="searchedsomething img" width="600">
<img src="Images/Add%20to%20Cart%20something.png" alt="searchedsomething img" width="600">
<img src="Images/Cart.png" alt="cart img" width="600">

## Use case 15: rimozione prodotti carrello

### Scenario 15.1 rimozione di un prodotto

#### L’utente clicca sul pulsante carrello

<img src="Images/Cart.png" alt="cart img" width="600">

#### L’utente seleziona i prodotti che vuole rimuovere dal carrello premendo la [X], Il sistema salva la modifica al carrello

<img src="Images/Cart%20with%20popup%20remove.png" alt="cartpopupremove img" width="600">

### Scenario 15.2 modifica quantita prodotti carrello

#### L’utente sceglie di quanto diminuire il numero di prodotti

<img src="Images/Cart.png" alt="cart img" width="600">

### Scenario 15.3 rimozione intero carrello

#### L’utente clicca il pulsante per eliminare l intero carrello, L’utente conferma l’eliminazione dell intero carrello

<img src="Images/Cart%20Clear%20popup.png" alt="cartclearpopup img" width="600">

#### Il sistema salva la modifica al carrello

<img src="Images/Cart%20empty.png" alt="cartempty img" width="600">

## Use case 17: Acquisto prodotti

#### L'utente clicca sul carrello

<img src="Images/Cart.png" alt="cart img" width="600">

#### L'utente clicca sul pulsante per fare il checkout

<img src="Images/Cart%20Payment%20popup.png" alt="cartpaypopup img" width="600">

#### Il sistema registra l'acquisto dei prodotti e svuota il carrello dell'utente

<img src="Images/Cart%20Payment%20popup%20confirmed.png" alt="cartpaypopupconfirmed img" width="600">
<img src="Images/Cart%20empty.png" alt="cartempty img" width="600">

## Use case 18: Storico acquisti

#### L'utente accede al suo profilo e clicca su “orders history” per visualizzare l’elenco degli acquisti

<img src="Images/Account%20Customer.png" alt="accountcustomer img" width="600" >
<img src="Images/Account%20Customer%20orders%20history.png" alt="accountcustomerorders img" width="600" >

## Use case 19: Visualizzazione home page

#### L'utente può navigare nella home page se loggato e vede prodotti consigliati

<img src="Images/Home.png" alt="home img" width="600" >

<!--
\<Report here the GUI that you propose for EZElectronics in CURRENT form, as received by teachers. You are free to organize it as you prefer. A suggested presentation matches the Use cases and scenarios defined in the Requirement document. The GUI can be shown as a sequence of graphical files (jpg, png) >
-->
