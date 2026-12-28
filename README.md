# Marketplace : microservice Paiement (Spring Boot, DDD, RabbitMQ)

**Réalisé par :** Rihab Ourari, groupe 4

## Prérequis
- JDK 17 ou plus
- IntelliJ IDEA (Maven inclus) ou Maven
- Docker Desktop pour RabbitMQ (ou RabbitMQ installé sur la machine)

## Lancer
1. Démarrer RabbitMQ : `docker compose up -d`
2. Dans IntelliJ : ouvrir `pom.xml` comme projet, puis lancer `PaiementApplication`.
   En ligne de commande : `mvn spring-boot:run`
3. Page de test dans le navigateur : http://localhost:8080/swagger-ui.html

Tests : `mvn test` (dans IntelliJ : clic droit sur `src/test/java`, puis Run). RabbitMQ n'est pas nécessaire.

## Scénario (PowerShell)
```powershell
$p = Invoke-RestMethod http://localhost:8080/paiements -Method Post -ContentType 'application/json' -Body '{"commandeId":"CMD-1","clientId":"CLI-1","montant":"125.500","methode":"CASH"}'
Invoke-RestMethod "http://localhost:8080/paiements/$($p.id)/confirmation" -Method Post -ContentType 'application/json' -Body '{"montantRecu":"130"}'
Invoke-RestMethod http://localhost:8080/clients/CLI-1/fidelite
```

## Voir RabbitMQ à l'œuvre
Ouvrir http://localhost:15672 (utilisateur `guest`, mot de passe `guest`).

Simuler le service Commande : onglet **Exchanges**, `marketplace.evenements`, **Publish message**,
routing key `commande.annulee`, contenu :
```json
{"id":"msg-1","donnees":{"commandeId":"CMD-1"}}
```
Le paiement de `CMD-1` passe à `REMBOURSE` :
`Invoke-RestMethod "http://localhost:8080/paiements?commandeId=CMD-1"`
