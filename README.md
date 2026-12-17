# TP 29 : RabbitMQ (Management) avec Docker + Exchange/Queue/Binding + Publish/Consume

Ce depot contient le travail realise pour le TP 29 sur RabbitMQ avec Docker, incluant la configuration de l'interface de management, la creation d'un exchange, d'une queue, le binding, ainsi que la publication et la consommation de messages.

## Etapes realisees

1. **Lancement de Docker** : Telechargement et execution du conteneur RabbitMQ avec l'image `rabbitmq:3.12.9-management` et les ports `15672` (web) et `5672` (AMQP).
2. **Interface Web** : Connexion a l'interface de management via `http://localhost:15672` avec `guest / guest`.
3. **Creation d'un Exchange** : Creation de l'exchange `2iteExchange` de type `direct`.
4. **Creation d'une Queue** : Creation de la queue `2iteQueue`.
5. **Binding** : Liaison de l'exchange `2iteExchange` a la queue `2iteQueue`.
6. **Publication / Consommation** : Publication d'un message de test et recuperation du message via l'onglet *Get messages*.

## Captures d'ecran des resultats

### 1. Page d'accueil et conteneur RabbitMQ
![Docker et Overview](images/overview.png)

### 2. Creation de l'Exchange 2iteExchange
![Exchange](images/exchange.png)

### 3. Creation de la Queue 2iteQueue
![Queue](images/queue.png)

### 4. Binding entre Exchange et Queue
![Binding](images/binding.png)

### 5. Publication et Consommation du Message
![Consume](images/consume.png)
