# PROG3

University project developed during the course of *Programmazione III*, third year of university. The repository contains a client-server email system written in JavaFX: a server that manages users and mailboxes, and a client that lets users log in, read, send, reply and delete emails.

## Repository structure

    PROG3/
    ├── Controllers/          JavaFX controllers
    │   ├── EmailBoxController.java
    │   ├── LoginController.java
    │   ├── NewEmailController.java
    │   └── ServerController.java
    ├── main/                 Application entry points
    │   ├── ClientMain.java
    │   └── ServerMain.java
    ├── Model/                Data model
    │   ├── Email.java
    │   ├── Server.java
    │   ├── ServerModel.java
    │   └── User.java
    ├── utils/                Utilities and sample data
    │   ├── IdMailCounter.java
    │   ├── Message.java
    │   ├── accounts.txt
    │   ├── idMailCounter.txt
    │   └── receipts/         Sample mailboxes
    ├── View/                 JavaFX FXML views
    │   ├── EmailBox.fxml
    │   ├── Login.fxml
    │   ├── NewEmail.fxml
    │   ├── Server.fxml
    │   └── images.png
    ├── ServerRunnable.java   Server-side request handler
    ├── .gitignore
    └── README.md

## Application

The project is a simple email system with two sides:

- **Server**: a JavaFX window that starts and stops a `ServerSocket` on port 9090. Each client request is handled by a `ServerRunnable` in a thread pool: login, inbox fetch, mail send and mail delete. Users and mailboxes are stored in JSON files under `utils/`.
- **Client**: a JavaFX application with a login window, a mailbox window and a compose window. The client sends a `Message` object over a socket and receives the response; the mailbox is refreshed every 5 seconds.

### Main classes

- `ClientMain` / `ServerMain`: JavaFX entry points for client and server.
- `LoginController`, `EmailBoxController`, `NewEmailController`: client-side controllers.
- `ServerController`: server-side controller.
- `Server`: `ServerSocket` loop with a fixed thread pool.
- `ServerRunnable`: handles a single client request (login, fillInbox, Mail, DeleteMail).
- `Email`, `User`: data model.
- `Message`: serializable request/response object.

### Data

- `utils/accounts.txt`: list of registered email addresses (JSON).
- `utils/receipts/*.txt`: one JSON file per user, containing their mailbox.
- `utils/idMailCounter.txt`: counter used to assign mail IDs.

## Notes

This repository is published to show the code, so it is not meant to be run out of the box: file paths for the data files are hard-coded (they were written for the original development machine), and the project expects a JavaFX environment. The paths are kept as placeholders to make the code readable.

## Known limitations and possible improvements

- Data file paths are hard-coded instead of being resolved relative to the project directory.
- `ServerRunnable` handles one request per connection; a persistent connection with a request loop would be more efficient.
- The client refreshes the inbox every 5 seconds by opening a new socket; a push notification from the server would be better.
- Error handling is mostly `printStackTrace` / `System.out.println`; a proper logging and alert system would improve the user experience.
- The `network` package present in an earlier version was removed: the socket logic is currently inside the controllers and `ServerRunnable`.

## Authors

- Federico Pitaccolo
- Marco Nonne
- Arianna Lezzi