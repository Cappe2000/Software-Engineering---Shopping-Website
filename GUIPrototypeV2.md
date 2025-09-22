# Graphical User Interface Prototype - FUTURE

Authors:

Date:

Version:

- [Use case 1: Registrazione](#use-case-1-registrazione)
- [Use case 2: Login](#use-case-2-login)
  - [Scenario 2.1: Login utente venditore](#scenario-21-utente-venditore)
- [Use case 3: Logout](#use-case-3-logout)
- [Use case 4: Visualizzazione informazioni utente](#use-case-4-visualizzazione-informazioni-utente)
  - [Scenario 4.1: TEST ONLY Visualizzazione informazioni di tutti gli utenti](#scenario-41-visualizzazione-informazioni-di-tutti-gli-utenti)
  - [Scenario 4.2: TEST ONLY Visualizzazione informazioni di tutti gli utenti con uno specifico ruolo](#scenario-42-visualizzazione-informazioni-di-tutti-gli-utenti-con-uno-specifico-ruolo)
  - [Scenario 4.3: TEST ONLY Visualizzazione informazioni di un utente specifico](#scenario-43-visualizzazione-informazioni-di-un-utente-specifico)
- [Use case 5: TEST ONLY Cancellazione utenti](#use-case-5-cancellazione-utenti)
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
- [Use case 20: Modifica prodotti in vendita](#use-case-20-modifica-prodotti-in-vendita)
- [Use case 21: Lista dei desideri](#use-case-21-lista-dei-desideri)
- [Use case 22: Pubblicità sul sito](#use-case-22-pubblicità-sul-sito)
- [Use case 23: Recensioni prodotti sul sito](#use-case-23-recensioni-prodotti-sul-sito)
- [Use case 24: Filtri di ricerca e ordinamento](#use-case-24-filtri-di-ricerca-e-ordinamento)

## Use Case 1: Registrazione

#### L’utente accede al sito

<!-- ![Home img](Imagesv2/Home%20no%20login.png) -->

<img src="Imagesv2/Home%20no%20login.png" alt="Homenologin img" width="600" >

#### L’utente clicca sul pulsante account (per la registrazione)

<img src="Imagesv2/Account%20Login.png" alt="login img" width="600" >

#### L’utente clicca sul pulsante Join us Now per la registrazione, se vuole iscriversi come venditore dovrà mandare una mail al supporto clienti

<img src="Imagesv2/Account%20Register.png" alt="Register img" width="600" >

#### L’utente inserisce i dati nei campi del sistema e clicca il pulsante sign in, il sistema salva le informazioni, l'utente ritorna alla pagina di login

<img src="Imagesv2/Account%20Login.png" alt="login img" width="600" >

#### Se l'username inserito è già stato registrato il sistema ritorna errore

<img src="Imagesv2/Account%20Register%20error.png" alt="registererror img" width="600" >

## Use Case 2: Login

#### L'utente accede al sito

<img src="Imagesv2/Home%20no%20login.png" alt="Homenologin img" width="600" >

#### L’utente clicca sul pulsante del login, L’utente inserisce username e password e clicca sul pulsante log in

<img src="Imagesv2/Account%20Login.png" alt="login img" width="600" >

#### Il sistema controlla i dati inseriti, Se la coppia username–password è corretta l’utente continua a visionare la pagina che visionava in precedenza ma ora come utente loggato.

<img src="Imagesv2/Home.png" alt="home img" width="600" >

### Scenario 2.1 Utente venditore

#### Se l'utente loggato corrisponde a un venditore è reindirizzato alla pagina come venditore

<img src="Imagesv2/Home%20Manager.png" alt="homemanager img" width="600" >

#### Se i dati inseriti non corrispondono a un account già registrato il sistema ritorna errore

<img src="Imagesv2/Account%20Login%20copy.png" alt="loginerror img" width="600" >

## Use Case 3: Logout

#### L'utente clicca Account e accede alla sua area personale

<img src="Imagesv2/Account%20Customer.png" alt="accountcustomer img" width="600" >

#### L’utente clicca sul pulsante di logout

<img src="Imagesv2/Account%20Customer%20Logout%20confirm.png" alt="accountcustomerlogout img" width="600" >

#### Il sistema processa il logout e reindirizza l’utente alla home

<img src="Imagesv2/Home%20no%20login.png" alt="Homenologin img" width="600" >

## Use case 4: Visualizzazione informazioni utente

#### L’utente clicca sul pulsante account

#### Il sistema reindirizza l’utente sulla sua pagina account dove puo vedere le informazioni sul suo profilo

<img src="Imagesv2/Account%20Customer.png" alt="accountcustomer img" width="600" >

<!-- Test only now
### Scenario 4.1: Visualizzazione informazioni di tutti gli utenti

#### L’utente clicca sul pulsante Help
<img src="Imagesv2/Home%20no%20login.png" alt="Homenologin img" width="600" >
<img src="Imagesv2/Help%20with%20search.png" alt="helpsearch img" width="600" >

#### L'utente clicca il pulsante return the list of all users, L'utente visualizza la lista di tutti gli utenti

<img src="Imagesv2/Help%20all%20users.png" alt="helpallusers img" width="600" >

### Scenario 4.2: Visualizzazione informazioni di tutti gli utenti con uno specifico ruolo.

#### L’utente clicca sul pulsante Help
<img src="Imagesv2/Help%20with%20search.png" alt="helpsearch img" width="600" >

#### L'utente clicca il pulsante return the list of all users with a specific role, L’utente seleziona il ruolo di cui vuole vedere gli utenti e clicca il pulsante per conferma.
<img src="Imagesv2/Help%20specific%20role%20popup.png" alt="helpspecificrolepop img" width="600" >


#### Il sistema visualizza un elenco di utenti che hanno il ruolo selezionato.
<img src="Imagesv2/Help%20specific%20role.png" alt="helpspecificrole img" width="600" >


### Scenario 4.3: Visualizzazione informazioni di un utente specifico.

#### L’utente clicca sul pulsante Help
<img src="Imagesv2/Help%20with%20search.png" alt="helpsearch img" width="600" >

#### L’utente clicca sul pulsante return a single user with a specific username. L’utente vede un popup e inserisce l’username dell’utente di cui vuole vedere le informazioni e conferma con il pulsante

<img src="Imagesv2/Help%20single%20user%20popup.png" alt="helpsingleuserpop img" width="600" >

#### Se l’utente esiste ne vengono mostrate le informazioni
<img src="Imagesv2/Help%20single%20user.png" alt="helpsingleuser img" width="600" >

#### Se l'utente non esiste viene mostrata una schermata di errore

<img src="Imagesv2/Help%20single%20user%20error.png" alt="helpsingleusererr img" width="600" >

## Use case 5: Cancellazione utenti

#### L'utente accede al sito e clicca sul pulsante Help
<img src="Imagesv2/Help%20with%20search.png" alt="helpsearch img" width="600" >

#### Il sistema reindirizza l’utente nella pagina Help, L’utente clicca sul pulsante return a single user with a specific username. L’utente vede un popup, inserisce l’username dell’utente da eliminare e conferma con il pulsante
<img src="Imagesv2/Help%20delete%20user%20popup.png" alt="helpdeleteuserpop img" width="600" >

#### L’account specificato se esiste viene cancellato
<img src="Imagesv2/Help%20delete%20user%20popup%20confirmed.png" alt="helpdeleteuserpopconf img" width="600" >

#### Se l'account non viene trovato viene mostrata una schermata d'errore

<img src="Imagesv2/Help%20delete%20user%20popup%20not%20confirmed.png" alt="helpdeleteuserpopnotconf img" width="600" >

-->

## Use case 6: Navigazione e-shop

#### L’utente accede al sito

<img src="Imagesv2/Home.png" alt="home img" width="600" >

#### L’utente puo cliccare sui prodotti per vedere i dettagli del prodotto e il loro prezzo

<img src="Imagesv2/Product%20information.png" alt="productinfo img" width="600" >

## Use case 7: Creazione di un nuovo prodotto

#### L’utente venditore clicca sul pulsante account, Il sistema carica la pagina dell’account

<img src="Imagesv2/Account%20Manager.png" alt="accountcustomer img" width="600" >

#### L'utente clicca Manage Products e accede alla sezione di gestione prodotti

<img src="Imagesv2/Account%20Manager%20Products%20Management.png" alt="accoutnmanagerprodmgm img" width="600" >

#### L’utente clicca sul pulsante per creare un nuovo prodotto

<img src="Imagesv2/Account%20Manager%20Add%20Product.png" alt="manageraddprod img" width="600" >

#### L'utente può inserire anche le immagini e l'immagine di default da mostrare per il prodotto inserito

<img src="Imagesv2/Account%20Manager%20Add%20Product%20Images.png" alt="manageraddprod img" width="600" >

#### L’utente inserisce le informazioni per la creazione del prodotto. L’utente clicca il pulsante per creare il prodotto

<img src="Imagesv2/Account%20Manager%20Add%20Product%20success.png" alt="manageraddprodsuc" width="600">

#### Se alcuni campi non sono compilati correttamente il sistema ritorna errore

<img src="Imagesv2/Account%20Manager%20Add%20Product%20ERROR.png" alt="manageraddproderr" width="600">

## Use case 8: Ricerca di un prodotto con il codice

#### L’utente inserisce il nome del prodotto nella barra di ricerca, e clicca il tasto per la ricerca. Il sistema ricerca il prodotto

<img src="Imagesv2/Searched%20something.png" alt="searchedsomething img" width="600">

#### Il sistema ritorna il prodotto che rispetta la descrizione

<img src="Imagesv2/Product%20information.png" alt="productinfo img" width="600" >

## Use case 9: Cancellazione di un prodotto

#### L’utente clicca sul pulsante account, Il sistema carica la pagina dell’account

<img src="Imagesv2/Account%20Manager.png" alt="accountcustomer img" width="600" >

#### L'utente clicca Manage Products e accede alla sezione di gestione prodotti

<img src="Imagesv2/Account%20Manager%20Products%20Management.png" alt="accoutnmanagerprodmgm img" width="600" >

#### L’utente clicca sul pulsante per la cancellazione di un prodotto

<img src="Imagesv2/Account%20Manager%20Delete%20product.png" alt="accountmanagerproddelete img" width="600" >

#### L’utente conferma con pulsante per cancellare il prodotto

<img src="Imagesv2/Account%20Manager%20Delete%20product%20Success.png" alt="accountmanagerdeletesuccess img" width="600">

## Use case 10: Vendita di un prodotto

#### Il manager clicca sul tasto account e poi manage products

<img src="Imagesv2/Account%20Manager%20Products%20Management.png" alt="accoutnmanagerprodmgm img" width="600" >

#### Il manager clicca sul pulsante con la penna e conferma la vendita dei prodotti che i clienti hanno acquistato inserendo la data di vendita

<img src="Imagesv2/Account%20Manager%20Mark%20Product.png" alt="accountmanagermark img" width="600" >

#### Il sistema registra la vendita dei prodotti e aggiorna lo storico degli utenti

<img src="Imagesv2/Account%20Manager%20Mark%20Product%20Success.png" alt="accountmanagermarkpop img" width="600" >

## Use case 11: Visione dei prodotti

### Scenario 11.1 Visionare tutti i prodotti

#### L'utente clicca su Categories

<img src="Imagesv2/Home.png" alt="home img" width="600">

#### L'utente clicca su All Products

<img src="Imagesv2/Home%20with%20Departments.png" alt="homewithdepartments img" width="600">

#### L'utente può visionare tutti i prodotti

<img src="Imagesv2/Products%20all.png" alt="productsall img" width="600">

### Scenario 11.2 Visionare prodotti per categoria

#### Utente loggato accede al sito e clicca sul pulsante Categories

<img src="Imagesv2/Home.png" alt="homewithdepartments img" width="600">

#### Utente clicca sul pulsante della categoria che vuole cercare

<img src="Imagesv2/Home%20with%20Departments.png" alt="homewithdepartments img" width="600">

#### Il sistema ricarica la pagina e fa visionare l’opzione filtrata e scelta dall’utente

<img src="Imagesv2/Search%20by%20category.png" alt="searchbycategory img" width="600">

### Scenario 11.3 Visionare prodotti per modello

#### Utente loggato accede al sito e scrive sulla search bar il modello da cercare

<img src="Imagesv2/Home.png" alt="homewithdepartments img" width="600">

#### Il sistema ricarica la pagina e fa visionare i prodotti trovati per quel modello

<img src="Imagesv2/Searched%20something.png" alt="searchedsomething img" width="600">

## Use case 12: Aggiunta prodotti in numero

#### L’utente clicca sul pulsante account

<img src="Imagesv2/Account%20Manager.png" alt="accountmanager img" width="600">

#### L’utente clicca su manage products

<img src="Imagesv2/Account%20Manager%20Products%20Management.png" alt="accountmanagerprodmng img" width="600">

#### L’utente clicca sul pulsante + SET

<img src="Imagesv2/Account%20Manager%20Add%20Set%20of%20products.png" alt="accountmanageraddset img" width="600">

#### L'utente può inserire anche le immagini e l'immagine di default da mostrare per il prodotto inserito

<img src="Imagesv2/Account%20Manager%20Add%20Product%20Images.png" alt="manageraddprod img" width="600" >

#### L’utente inserisce i dati del modello che vuole inserire con la quantita. Il sistema aggiorna e conclude la modifica

<img src="Imagesv2/Account%20Manager%20Add%20Set%20of%20products%20confirmed.png" alt="accountmanageraddsetconf img" width="600">

#### Se i dati non sono stati scritti corretamente il sistema ritorna errore

<img src="Imagesv2/Account%20Manager%20Add%20Set%20of%20products%20ERROR.png" alt="accountmanageraddseterr img" width="600">

## Use case 13: Gestione carrello

#### L'utente clicca sul suo carrello per vedere i prodotti inseriti

<img src="Imagesv2/Cart.png" alt="cart img" width="600">

## Use case 14: Aggiunta prodotti nel carrello

#### L’utente cerca i prodotti che vuole aggiungere al carrello

<img src="Imagesv2/Home.png" alt="home img" width="600" >

#### Seleziona i prodotti e li aggiunge al carrello, Salva il carrello per dopo oppure lo compra

<img src="Imagesv2/Searched%20something.png" alt="searchedsomething img" width="600">
<img src="Imagesv2/Add%20to%20Cart%20something.png" alt="searchedsomething img" width="600">
<img src="Imagesv2/Cart.png" alt="cart img" width="600">

## Use case 15: rimozione prodotti carrello

### Scenario 15.1 rimozione di un prodotto

#### L’utente clicca sul pulsante carrello

<img src="Imagesv2/Cart.png" alt="cart img" width="600">

#### L’utente seleziona i prodotti che vuole rimuovere dal carrello premendo la [X], Il sistema salva la modifica al carrello

<img src="Imagesv2/Cart%20with%20popup%20remove.png" alt="cartpopupremove img" width="600">

### Scenario 15.2 modifica quantita prodotti carrello

#### L’utente sceglie di quanto diminuire il numero di prodotti

<img src="Imagesv2/Cart.png" alt="cart img" width="600">

### Scenario 15.3 rimozione intero carrello

#### L’utente clicca il pulsante per eliminare l intero carrello, L’utente conferma l’eliminazione dell intero carrello

<img src="Imagesv2/Cart%20Clear%20popup.png" alt="cartclearpopup img" width="600">

#### Il sistema salva la modifica al carrello

<img src="Imagesv2/Cart%20empty.png" alt="cartempty img" width="600">

## Use case 17: Acquisto prodotti

#### L'utente clicca sul carrello

<img src="Imagesv2/Cart.png" alt="cart img" width="600">

#### L'utente clicca sul pulsante per fare il checkout

<img src="Imagesv2/Cart%20Payment%20popup.png" alt="cartpaypopup img" width="600">

#### L'utente viene reinderizzato alla pagina di checkout per inserire dati di spedizione e scegliere la modalità di pagamento

<img src="Imagesv2/Cart%20Payment%20page.png" alt="cartpaypage img" width="600">

#### Il sistema reinderizza l'utente alla pagina del servizio selezionato per il pagamento, se il pagamento va a buon fine registra l'acquisto dei prodotti e svuota il carrello dell'utente

<img src="Imagesv2/Cart%20Payment%20popup%20confirmed.png" alt="cartpaypopupconfirmed img" width="600">
<img src="Imagesv2/Cart%20empty.png" alt="cartempty img" width="600">

## Use case 18: Storico acquisti

#### L'utente accede al suo profilo e clicca su Orders history per visualizzare l’elenco degli acquisti

<img src="Imagesv2/Account%20Customer.png" alt="accountcustomer img" width="600" >
<img src="Imagesv2/Account%20Customer%20orders%20history.png" alt="accountcustomerorders img" width="600" >

## Use case 19: Visualizzazione home page

#### L'utente può navigare nella home page e vede prodotti consigliati

<img src="Imagesv2/Home.png" alt="home img" width="600" >
<img src="Imagesv2/Home%202.png" alt="home2 img" width="600">

## Use case 20: Modifica prodotti in vendita

#### L'utente manager accede al suo account e clicca Manage products e accede alla sezione di gestione prodotti

<img src="Imagesv2/Account%20Manager.png" alt="accountcustomer img" width="600" >
<img src="Imagesv2/Account%20Manager%20Products%20Management.png" alt="accoutnmanagerprodmgm img" width="600" >

#### L'utente può aggiungere un prezzo scontato a un prodotto cliccando il pulsante con la penna e confermando il nuovo prezzo

<!--
<img src="Imagesv2/Account%20Manager%20Add%20Product.png" alt="manageraddprod img" width="600" >
<img src="Imagesv2/Account%20Manager%20Add%20Product%20Imagesv2.png" alt="manageraddprod img" width="600" >
-->
<img src="Imagesv2/Account%20Manager%20Mark%20Product.png" alt="accountmngsalemark img" width="600">
<img src="Imagesv2/Account%20Manager%20Mark%20Product%20Success.png" alt="accountmanagermarkpop img" width="600" >

## Use case 21: Lista dei desideri

#### L'utente può aggiungere un prodotto alla lista dei desideri cliccando sul pulsante Add to wish list nella pagina di informazioni del prodotto desiderato

<img src="Imagesv2/Product%20information.png" alt="productinfo img" width="600" >
<img src="Imagesv2/Add%20to%20Wish%20Product%20information.png" alt="addtowish img" width="600" >

#### L'utente accede alla sua wish list e può condividere il link ad altre persone dalla propria pagina account, inoltre può modificare la sua wish list

<img src="Imagesv2/Wish%20List.png" alt="wishlist img" width="600">

## Use case 22: Pubblicità sul sito

#### L'utente può incontrare della pubblicità nel sito, con link che rimandano a siti esterni

<img src="Imagesv2/Home.png" alt="home img" width="600" >

## Use case 23: Recensioni prodotti sul sito

#### L'utente apre una pagina di un prodotto e ne può vedere le recensioni. Le recensioni del modello visualizzato sono create da altri utenti cliccando su Check reviews

<img src="Imagesv2/Product%20information.png" alt="productinfo img" width="600" >

#### L'utente può anche inserire una recensione nella stessa pagina

<img src="Imagesv2/Product%20information%20reviews.png" alt="productinforev" width="600">

## Use case 24: Filtri di ricerca e ordinamento

#### L'utente fa una ricerca di un modello di prodotto

#### L'utente può ordinare per prezzo crescente e decrescente oltre che per Best Match sul modello

<img src="Imagesv2/Searched%20something.png" alt="searchedsomething img" width="600">

#### L'utente clicca su Filters e seleziona i filtri che desidere applicare alla ricerca e conferma con il pulsante Show Results

<img src="Imagesv2/Searched%20with%20filters.png" alt="searchedsomething img" width="600">

<!--
\<Report here the GUI that you propose for EZElectronics in FUTURE form, as proposed by the team. You are free to organize it as you prefer. A suggested presentation matches the Use cases and scenarios defined in the Requirement document. The GUI can be shown as a sequence of graphical files (jpg, png) >  -->
