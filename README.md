# TP 29 : RabbitMQ (Management) avec Docker + Exchange/Queue/Binding + Publish/Consume

Ce depot contient le travail realise pour le TP 29 sur RabbitMQ avec Docker, incluant la configuration de l'interface de management, la creation d'un exchange, d'une queue, le binding, ainsi que la publication et la consommation de messages.

## Contenu du TP

- Lancement du conteneur Docker RabbitMQ (image `rabbitmq:3.12.9-management`).
- Acces a l'interface web de management (`http://localhost:15672`, identifiants par defaut `guest` / `guest`).
- Creation d'un exchange nomme `2iteExchange`.
- Creation d'une queue nommee `2iteQueue`.
- Realisation du binding entre l'exchange et la queue.
- Publication d'un message et verification de sa reception dans la queue.
- Lecture du message (Get messages) avec le payload attendu.

## Captures d'ecran des resultats

### 1. Interface Web RabbitMQ - Vue d'ensemble (Overview)
![Overview](screenshots/overview.png)

### 2. Creation de l'Exchange (2iteExchange)
![Exchange](screenshots/exchange.png)

### 3. Creation de la Queue (2iteQueue)
![Queue](screenshots/queue.png)

### 4. Binding Exchange / Queue
![Binding](screenshots/binding.png)

### 5. Publication et Consommation du Message
![Consume](screenshots/consume.png)
