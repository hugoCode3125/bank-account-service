# bank-account-service

Service Spring Boot de gestion de comptes bancaires exposé en REST et en GraphQL.

## Fonctionnalités

- Lister, consulter, créer, modifier et supprimer des comptes bancaires via REST sous `/api`.
- Exposer des requêtes et mutations GraphQL pour les comptes (`accountsLists`, `accountById`, `addBankAccount`, `delete`).
- Persister les comptes et les clients avec JPA dans une base H2 en mémoire.
- Créer automatiquement trois clients et cinq comptes par client au démarrage.
- Convertir les entités avec des DTO et `BeanUtils` dans `AccountMapper`.
- Activer la console H2, GraphiQL, Spring Data REST et l'interface OpenAPI.

## Stack technique

- Java 25
- Spring Boot 4.1.1
- Spring Web MVC, Spring Data JPA, Spring Data REST
- Spring GraphQL
- H2
- Lombok
- springdoc-openapi 3.1.0
- Maven Wrapper

## Architecture

Les contrôleurs REST et GraphQL reçoivent les requêtes. `AccountServiceImpl` traite la création d'un compte, `AccountMapper` convertit les DTO, puis les repositories Spring Data accèdent à H2. L'entité `Customer` est liée à plusieurs `BankAccount`.

```mermaid
flowchart LR
    REST[AccountRestControntroller] --> SERVICE[AccountService]
    GQL[BankAccountGraphqlController] --> SERVICE
    SERVICE --> MAPPER[AccountMapper]
    SERVICE --> REPO[BankAccountRepository]
    REPO --> DB[(H2)]
    REPO --> CUSTOMER[CustomerRepository]
```

## Installation et lancement

Prérequis : JDK 25.

```bash
./mvnw spring-boot:run
```

Ou avec Maven installé :

```bash
mvn spring-boot:run
```

Construction du jar :

```bash
./mvnw clean package
java -jar target/bank-account-service-0.0.1-SNAPSHOT.jar
```

Configuration actuelle :

- Base : `jdbc:h2:mem:account-db`
- Console H2 : `http://localhost:8080/h2-console`
- GraphiQL : `http://localhost:8080/graphiql`
- API REST : `http://localhost:8080/api/bankAccounts`

## Auteur

Hugues Ouedraogo, élève-ingénieur ENSET Mohammedia
