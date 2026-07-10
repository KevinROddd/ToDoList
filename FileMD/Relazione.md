# Relazione tecnica – Sviluppo applicazione To-Do List

## Tirocinio estivo 2026

## Introduzione

Durante il periodo di tirocinio presso **Finsoft S.r.l.** è stato sviluppato un progetto web consistente nella realizzazione di un'applicazione **To-Do List**, pensata per consentire agli utenti di organizzare le proprie attività quotidiane in modo semplice, intuitivo ed efficace.

L'obiettivo del progetto era applicare concretamente le conoscenze acquisite durante il percorso scolastico, affrontando tutte le principali fasi dello sviluppo di un'applicazione web:

- progettazione del database;
- sviluppo del backend;
- realizzazione dell'interfaccia grafica;
- gestione della comunicazione tra client e server.

Il progetto è stato sviluppato in gruppo utilizzando strumenti di versionamento del codice e un database remoto, simulando un ambiente di lavoro il più possibile vicino a quello professionale.

---

# Obiettivi del progetto

- Realizzare un'applicazione web completa;
- Permettere agli utenti di registrarsi e autenticarsi;
- Consentire la gestione delle attività personali;
- Organizzare le attività tramite categorie;
- Implementare la condivisione delle attività tra utenti;
- Sviluppare un'interfaccia semplice e intuitiva;
- Utilizzare un database remoto per la memorizzazione dei dati;
- Collaborare in team mediante GitHub.

---

# Tecnologie utilizzate

## Backend
### PHP
PHP è stato utilizzato per implementare tutta la logica applicativa, la gestione degli utenti, l'autenticazione, la comunicazione con il database e la gestione delle richieste provenienti dal frontend.

## Frontend

- HTML5
- CSS3
- JavaScript

HTML è stato utilizzato per la struttura delle pagine, CSS per la grafica e lo stile dell'applicazione, mentre JavaScript ha permesso di rendere l'interfaccia più dinamica e migliorare l'esperienza dell'utente.

## Database

È stato utilizzato un database **MySQL** ospitato su **Aiven**. Per la gestione del database è stato utilizzato **DBeaver**.

## Server Web

Durante lo sviluppo è stato utilizzato **Apache**, eseguito tramite **XAMPP**, per ospitare localmente l'applicazione PHP.

## Versionamento

Per la collaborazione è stato utilizzato **GitHub**.

---

# Architettura del progetto

L'applicazione comprende:

- Gestione autenticazione
- Gestione utenti
- Gestione categorie
- Gestione attività
- Gestione condivisione delle attività
- Componenti grafici
- API dedicate alle diverse funzionalità

---

# Database

## Users

- Identificativo utente
- Nome
- Email
- Password cifrata

## Categories

Categorie personalizzate associate al proprietario.

## Tasks

- Titolo
- Descrizione
- Categoria
- Stato di completamento
- Utente proprietario

## Shared Tasks

Gestisce la condivisione delle attività tra utenti.

---

# Funzionalità implementate

## Registrazione

Creazione dell'account con validazione dei dati.

## Login

Autenticazione tramite credenziali e sessioni PHP.

## Gestione attività

- Creazione
- Modifica
- Eliminazione
- Visualizzazione
- Completamento

Funzionalità CRUD.

## Gestione categorie

Organizzazione delle attività.

## Condivisione delle attività

Condivisione delle task con altri utenti.

---

# Interfaccia grafica

Interfaccia semplice e intuitiva.

---

# Sicurezza

- Sessioni PHP
- Separazione frontend/backend
- Query gestite dal server
- Codice organizzato in componenti

---

# Strumenti utilizzati

- Visual Studio Code
- GitHub
- XAMPP
- Apache
- PHP
- HTML
- CSS
- JavaScript
- MySQL
- Aiven
- DBeaver

---

# Difficoltà incontrate

- Progettazione database
- Relazioni tra tabelle
- Condivisione task
- Comunicazione frontend/backend
- Collaborazione con GitHub
- Risoluzione conflitti

---

# Competenze acquisite

- Sviluppo web
- PHP
- Database relazionali
- MySQL
- Aiven
- Git e GitHub
- Lavoro in team
- Debugging
- Organizzazione software

---

# Conclusioni

Il progetto ha rappresentato un'importante esperienza formativa, permettendo di applicare in un contesto reale le competenze acquisite durante il percorso scolastico. Ha consolidato le competenze tecniche, migliorato il lavoro di squadra e mostrato l'importanza di una progettazione accurata del software e del database.
