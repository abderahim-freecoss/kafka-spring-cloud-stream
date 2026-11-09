# Kafka Spring Cloud Stream

Application de démonstration qui publie des événements de page dans Kafka et affiche leur agrégation en temps réel avec Spring Cloud Stream et Kafka Streams.

## Démarrage

Prérequis : Java 21, Docker et Docker Compose.

```cmd
docker compose up -d
mvnw.cmd spring-boot:run
```

Sur Linux ou macOS, lancer `./mvnw spring-boot:run`. L’interface est accessible à l’adresse `http://localhost:8080/`.

## Tester le flux

- `GET /publish?name=home&topic=t3` publie un événement de page sur `t3`.
- `GET /analytics` diffuse les compteurs par page via Server-Sent Events. Le navigateur peut les afficher depuis l’interface.

```cmd
curl.exe "http://localhost:8080/publish?name=home&topic=t3"
curl.exe -N "http://localhost:8080/analytics"
```

Le producteur de démonstration alimente `t3`. Kafka Streams lit `t3`, conserve les agrégats dans `count-store` et publie les résultats sur `t4`.

Pour arrêter Kafka et ZooKeeper, lancer `docker compose down`.
