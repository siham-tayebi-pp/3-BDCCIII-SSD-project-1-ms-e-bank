# Compte rendu complet : Projet eBank

**Étudiante :** Siham Tayebi (BDCCIII)
**Module :** Systèmes distribués, projet 1 : eBank

Ce compte rendu regroupe les trois parties du projet :

1. **Partie 1 : architecture microservices** (Customer Service, eBank Service, API Gateway, Discovery Service, OpenFeign, Resilience4j).
2. **Partie 2 : chatbot avec Spring AI et MCP** (`ebank-bot`, mémoire, outils MCP, Discord et Telegram).
3. **Partie 3 : frontend Angular** (comptes, chatbot, gestion d'état, intercepteur, Markdown et streaming).

> **Note sur les images :** toutes les captures d'origine sont conservées avec leurs noms de fichiers. Les fichiers `img_71.png` à `img_75.png` sont utilisés à la fois dans la partie 2 (intégration Discord) et dans la partie 3 (frontend Angular). Les références sont donc identiques dans le texte, et les images doivent être conservées dans le dossier `images` sous leurs noms d'origine, ou renommées avec un préfixe (par exemple `partie2_img_71.png`) en modifiant alors les références correspondantes.

---

# PARTIE 1 : Architecture microservices

# Compte rendu : Projet eBank (architecture microservices)

## 1. Présentation du projet eBank

Dans ce projet, nous allons développer une application **eBank basée sur une architecture microservices**.

L'application sera composée de deux microservices métier principaux :

* **Customer Service** : ce microservice sera responsable de la gestion des clients (*Customers*).
* **eBank Service** : ce microservice sera responsable de la gestion des comptes bancaires (*Accounts*).

### Communication entre les microservices

Une relation existe entre les deux microservices, puisqu'un **compte bancaire appartient à un Customer**.

Pour permettre aux deux microservices de communiquer entre eux, nous allons utiliser une **communication REST synchrone** basée sur **OpenFeign**.

OpenFeign permettra à un microservice d'appeler facilement les endpoints REST de l'autre microservice lorsqu'une interaction entre les deux services sera nécessaire.

### Infrastructure des microservices

Pour gérer l'architecture distribuée et faciliter l'accès aux différents services, nous allons mettre en place plusieurs composants :

* **API Gateway** : point d'entrée vers les microservices.
* **Discovery Service** : permet aux microservices de s'enregistrer et de se découvrir dynamiquement.
* **Config Service** : permet de centraliser et de gérer la configuration des différents microservices.

Une fois ces différents composants créés, nous allons tester l'ensemble de l'architecture à travers un **frontend Angular**.

### Intégration de Spring AI et création du chatbot

Après avoir mis en place l'architecture de base, nous allons intégrer **Spring AI** afin de créer un nouveau microservice appelé **eBank Chatbot Service**.

Ce chatbot sera basé sur un **LLM (Large Language Model)** et permettra aux utilisateurs de poser des questions concernant leurs clients, leurs comptes et les fonctionnalités disponibles dans l'application eBank.

L'utilisateur pourra envoyer une question depuis le **frontend Angular** via le protocole **HTTP**.

Le chatbot devra alors :

1. Recevoir et analyser la question de l'utilisateur.
2. Comprendre l'intention de la question.
3. Déterminer quel microservice doit être contacté pour obtenir les informations nécessaires.
4. Appeler le service approprié.
5. Récupérer les données nécessaires.
6. Générer une réponse pertinente à partir des informations récupérées.
7. Retourner la réponse à l'utilisateur.

### Utilisation de MCP

Pour permettre au chatbot d'interagir avec les différents services, nous allons utiliser le **Model Context Protocol (MCP)**.

Nous utiliserons notamment le **transport Streamable HTTP** afin de permettre la communication entre le chatbot et les serveurs MCP.

Le point le plus important du chatbot sera sa capacité à **déterminer quel service doit être contacté en fonction de la question de l'utilisateur**.

Par exemple :

* Une question concernant les informations d'un client → **Customer Service**.
* Une question concernant un compte bancaire → **eBank Service**.
* Une question nécessitant des informations provenant des deux services → le chatbot devra être capable d'interagir avec les deux services.

Le chatbot ne devra donc pas simplement générer une réponse à partir du LLM : il devra également être capable de **sélectionner et d'utiliser les bons outils/services** afin de produire une réponse basée sur les données réelles de l'application.

### Intégration de Telegram

Enfin, nous allons intégrer un **client Telegram** afin de permettre aux utilisateurs d'interagir avec le chatbot directement depuis Telegram.

L'utilisateur pourra poser ses questions directement dans Telegram.

Dans ce cas, les requêtes passeront par **l'API Telegram** et pourront communiquer avec le **Chatbot Service sans passer directement par l'API Gateway** utilisée par le frontend Angular.

Le chatbot recevra donc les questions provenant de deux sources :

* **Frontend Angular → HTTP → Chatbot Service**
* **Telegram → Telegram API → Chatbot Service**

Dans les deux cas, le chatbot devra analyser la question, déterminer le ou les services nécessaires, récupérer les informations appropriées et générer la réponse finale.

### Architecture globale

L'architecture finale du projet sera donc composée des éléments suivants :

```text
                         ┌──────────────────┐
                         │   Angular        │
                         │    Frontend      │
                         └────────┬─────────┘
                                  │ HTTP
                                  ▼
                         ┌──────────────────┐
                         │   API Gateway    │
                         └────────┬─────────┘
                                  │
             ┌────────────────────┼────────────────────┐
             │                    │                    │
             ▼                    ▼                    ▼
      ┌─────────────┐      ┌─────────────┐     ┌──────────────┐
      │   Customer  │      │   eBank     │     │   Chatbot    │
      │   Service   │◄────►│   Service   │     │   Service    │
      └─────────────┘      └─────────────┘     └───────┬──────┘
             │                    │                    │
             │                    │                    │ MCP
             │                    │                    ▼
             │                    │             ┌──────────────┐
             │                    │             │ MCP Servers  │
             │                    │             └──────────────┘
             │                    │
             └────────────┬───────┘
                          │
                   Discovery Service
                   Config Service


      ┌─────────────────┐
      │    Telegram     │
      │     Client      │
      └────────┬────────┘
               │
               ▼
        ┌──────────────┐
        │ Telegram API │
        └──────┬───────┘
               │
               ▼
        ┌──────────────┐
        │   Chatbot    │
        │   Service    │
        └──────────────┘
```

L'objectif final est donc de construire une **application eBank moderne basée sur les microservices**, puis d'y intégrer un **chatbot intelligent basé sur Spring AI et un LLM**, capable de comprendre les questions des utilisateurs, de sélectionner automatiquement les services nécessaires via **MCP**, de récupérer les données appropriées et de générer une réponse contextualisée, avec une interaction possible à la fois depuis **Angular et Telegram**.

---

## 2. Création du projet parent

Voici le projet que nous avons créé, sans aucune dépendance. Ensuite, nous allons y ajouter les microservices un par un.

![img.png](images/img.png)

---

## 3. Customer Service

### 3.1 Création du microservice

![img_2.png](images/img_2.png)

**Dépendances :**

| Dépendance | Rôle |
|---|---|
| Spring Web | Création de l'API REST |
| Spring Data JPA | Accès aux données |
| H2 Database | Base de données en mémoire |
| Lombok | Réduction du code répétitif (getters, setters, constructeurs, builder) |
| Eureka Discovery Client | Permet au microservice de **s'enregistrer** auprès du Discovery Service |
| Config Client | Permet au microservice de **chercher sa configuration** auprès du Config Service |
| Actuator | **Monitoring** du microservice |

> La dépendance **MCP** sera ajoutée plus tard, lorsque nous arriverons à la partie Chatbot.

![img_1.png](images/img_1.png)

### 3.2 Structure des packages

On crée les packages suivants :

* `entities` : `Customer`
  ![img_3.png](images/img_3.png)
* `repositories` : `CustomerRepository`
  ![img_4.png](images/img_4.png)
* `services` : `CustomerService`
  ![img_5.png](images/img_5.png)
* `controllers` : `CustomerRestController`
  ![img_6.png](images/img_6.png)

### 3.3 Entité `Customer`

```java
package net.tayebi.customerservice.entities;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;
import lombok.*;

@Entity
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class Customer {
    @Id @GeneratedValue
    private Long id;
    private String name;
    private String email;
}
```

### 3.4 Repository `CustomerRepository`

```java
package net.tayebi.customerservice.repositories;

import net.tayebi.customerservice.entities.Customer;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface CustomerRepository extends JpaRepository<Customer, Long> {

}
```

### 3.5 Service `CustomerService`

```java
package net.tayebi.customerservice.services;

import net.tayebi.customerservice.entities.Customer;
import net.tayebi.customerservice.repositories.CustomerRepository;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class CustomerService {

    private final CustomerRepository customerRepository;

    public CustomerService(CustomerRepository customerRepository) {
        this.customerRepository = customerRepository;
    }

    public List<Customer> getAllCustomers() {
        return customerRepository.findAll();
    }

    public Customer findCustomerById(Long id) {
        return customerRepository.findById(id)
                .orElseThrow(() -> new RuntimeException(String.format("Customer with id %s not found", id)));
    }

    public Customer createCustomer(Customer customer) {
        return customerRepository.save(customer);
    }
}
```

### 3.6 Contrôleur `CustomerRestController`

```java
package net.tayebi.customerservice.controllers;

import net.tayebi.customerservice.entities.Customer;
import net.tayebi.customerservice.services.CustomerService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
public class CustomerRestController {

    @Autowired
    private CustomerService customerService;

    @GetMapping("/customers")
    public List<Customer> getAllCustomers() {
        return customerService.getAllCustomers();
    }

    @GetMapping("/customers/{id}")
    public Customer findCustomerById(@PathVariable Long id) {
        return customerService.findCustomerById(id);
    }

    @PostMapping("/customers")
    public Customer createCustomer(@RequestBody Customer customer) {
        return customerService.createCustomer(customer);
    }
}
```

**Différence entre `@PathVariable` et `@RequestBody` :**

* `@PathVariable` → la donnée se trouve **dans l'URL** (ex. `/customers/3`).
* `@RequestBody` → la donnée (l'objet) se trouve **dans le corps de la requête**, et non dans l'URL.

**Gestion des exceptions :**

* `@ControllerAdvice` (ou `@RestControllerAdvice`) permet de **gérer les exceptions de manière centralisée**.
* On peut aussi créer des `@ExceptionHandler` : lorsqu'une exception est levée, on l'intercepte et on renvoie une réponse HTTP appropriée (ex. 404 au lieu d'une erreur 500).

### 3.7 `CommandLineRunner` : initialisation des données

On ajoute un bean qui sert à créer nos customers au démarrage :

```java
package net.tayebi.customerservice;

import net.tayebi.customerservice.entities.Customer;
import net.tayebi.customerservice.services.CustomerService;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

import java.util.List;

@SpringBootApplication
public class CustomerServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(CustomerServiceApplication.class, args);
    }

    @Bean
    public CommandLineRunner start(CustomerService customerService) {
        return args -> {
            List<String> names = List.of("siham", "imane", "omar", "ali", "fouzia");
            names.forEach(name -> {
                customerService.createCustomer(
                        Customer.builder()
                                .name(name)
                                .email(name + "@gmail.com")
                                .build()
                );
            });
        };
    }
}
```

### 3.8 Configuration (`application.properties`)

On **désactive** :

* `spring.cloud.config.enabled=false` : sinon le microservice va chercher un service de configuration centralisé (qui n'existe pas encore).
* `eureka.client.enabled=false` : sinon il va essayer de s'enregistrer auprès d'Eureka (qui n'existe pas encore).
* `spring.cloud.config.discovery.enabled=false` : sinon il va essayer de trouver le Config Service via la découverte.

```properties
spring.application.name=customer-service
server.port=8056
spring.cloud.config.discovery.enabled=false
spring.cloud.config.enabled=false
eureka.client.enabled=false
spring.datasource.url=jdbc:h2:mem:customers-db
spring.h2.console.enabled=true
```

### 3.9 Test de l'application

On démarre l'application puis on consulte : <http://localhost:8056/customers>

![img_7.png](images/img_7.png)

Voilà tous nos customers. On peut aussi consulter la base de données via la console H2 : <http://localhost:8056/h2-console>

Et voilà, la console affiche tous nos customers :

![img_8.png](images/img_8.png)

### 3.10 Documentation Swagger

Ensuite, on ajoute la documentation Swagger :

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.1.1</version>
</dependency>
```

Et voilà notre documentation de l'API web : <http://localhost:8056/swagger-ui/index.html>

![img_9.png](images/img_9.png)

On teste donc les endpoints :

**GET `/customers`**

![img_10.png](images/img_10.png)

**POST `/customers`**

![img_11.png](images/img_11.png)

**GET `/customers/{id}`**

![img_12.png](images/img_12.png)

---

## 4. eBank Service

On passe à la création de notre **eBank Service**, avec les **mêmes dépendances** que Customer Service.

![img_13.png](images/img_13.png)

On ajoute aussi les packages suivants :

```text
entities
└── BankAccount

repositories
└── BankAccountRepository

services
└── BankAccountService

controllers
└── BankAccountController

model
└── Customer
```

### 4.1 Entité `BankAccount`

```java
package net.tayebi.ebankservice.entities;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Transient;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import net.tayebi.ebankservice.model.Customer;

import java.util.Date;

@Entity
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class BankAccount {
    @Id
    private String id;
    private Date createdAt;
    private double balance;
    private String type;
    private Long customerId;
    @Transient
    private Customer customer;
}
```

> `@Transient` : le champ `customer` n'est **pas persisté** en base. Il est rempli dynamiquement via OpenFeign à partir de `customerId`.

### 4.2 Modèle `Customer` (côté eBank Service)

```java
package net.tayebi.ebankservice.model;

import lombok.*;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Customer {
    private Long id;
    private String name;
    private String email;
}
```

### 4.3 Repository `BankAccountRepository`

```java
package net.tayebi.ebankservice.repositories;

import net.tayebi.ebankservice.entities.BankAccount;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface BankAccountRepository extends JpaRepository<BankAccount, String> {

    List<BankAccount> findByCustomerId(Long id);
}
```

### 4.4 Service `BankAccountService` (version initiale)

```java
package net.tayebi.ebankservice.services;

import net.tayebi.ebankservice.entities.BankAccount;
import net.tayebi.ebankservice.repositories.BankAccountRepository;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class BankAccountService {

    private final BankAccountRepository accountRepository;

    public BankAccountService(BankAccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    public List<BankAccount> getAllBankAccounts() {
        return accountRepository.findAll();
    }

    public BankAccount getBankAccountById(String id) {
        return accountRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("Account not found"));
    }

    public BankAccount save(BankAccount bankAccount) {
        return accountRepository.save(bankAccount);
    }
}
```

### 4.5 Contrôleur `BankAccountController`

```java
package net.tayebi.ebankservice.controllers;

import net.tayebi.ebankservice.entities.BankAccount;
import net.tayebi.ebankservice.services.BankAccountService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
public class BankAccountController {

    @Autowired
    private BankAccountService bankAccountService;

    @GetMapping("/accounts")
    public List<BankAccount> getAllBankAccounts() {
        return bankAccountService.getAllBankAccounts();
    }

    @GetMapping("/accounts/{id}")
    public BankAccount getBankAccountById(@PathVariable String id) {
        return bankAccountService.getBankAccountById(id);
    }

    @PostMapping("/accounts")
    public BankAccount save(@RequestBody BankAccount bankAccount) {
        return bankAccountService.save(bankAccount);
    }
}
```

### 4.6 `CommandLineRunner` : création des comptes

On ajoute un bean dans la classe principale pour créer des comptes (5 comptes pour chacun des 3 premiers customers) :

```java
package net.tayebi.ebankservice;

import net.tayebi.ebankservice.entities.BankAccount;
import net.tayebi.ebankservice.services.BankAccountService;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class EbankServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(EbankServiceApplication.class, args);
    }

    @Bean
    CommandLineRunner init(BankAccountService bankAccountService) {
        return args -> {
            for (long i = 1; i <= 3; i++) {
                for (int j = 0; j < 5; j++) {
                    bankAccountService.save(
                            BankAccount.builder()
                                    .type(Math.random() > 0.5 ? "CURRENT_ACCOUNT" : "SAVING_ACCOUNT")
                                    .balance(1000 + Math.random() * 60000)
                                    .customerId(i)
                                    .build());
                }
            }
        };
    }
}
```

### 4.7 Configuration d'eBank Service

```properties
spring.application.name=ebank-service
server.port=8057
eureka.client.enabled=false
spring.cloud.config.enabled=false
spring.cloud.config.discovery.enabled=false
spring.datasource.url=jdbc:h2:mem:accounts-db
spring.h2.console.enabled=true
```

On exécute, puis on teste.

### 4.8 Swagger

Avant de tester, on ajoute aussi Swagger :

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.1.1</version>
</dependency>
```

![img_14.png](images/img_14.png)

On teste donc notre API.

**Test de `GET /accounts` (get all)**

![img_15.png](images/img_15.png)

**Test de `GET /accounts/{id}` (get by id)**

![img_17.png](images/img_17.png)

---

## 5. API Gateway

On passe à la création de notre **Gateway Service**, avec les dépendances :

* Reactive Gateway
* Discovery Client (Eureka Discovery Client)
* Actuator

![img_16.png](images/img_16.png)

### 5.1 Routage statique

Pour le **routage statique**, on utilise un fichier de configuration `application.yml` :

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: r1
              uri: http://localhost:8056
              predicates:
                - Path=/customers/**
            - id: r2
              uri: http://localhost:8057
              predicates:
                - Path=/accounts/**
```

> Attention : en YAML, l'**indentation** est essentielle, et il ne faut pas d'espace dans `Path=/customers/**`.

On passe ensuite à la configuration de la Gateway, et on **désactive Eureka** car le Discovery Service n'est pas encore créé :

```properties
spring.application.name=gateway-service
server.port=9999
eureka.client.enabled=false
spring.cloud.config.enabled=false
```

Et voilà, on teste. Ça marche : <http://localhost:9999/customers>

![img_18.png](images/img_18.png)

Et ça marche aussi : <http://localhost:9999/accounts>

![img_19.png](images/img_19.png)

---

## 6. Discovery Service (Eureka Server)

Ça, c'était le routage statique. On passe maintenant à la création de notre **Discovery Service**, avec les dépendances :

* Eureka Server
* Actuator

![img_20.png](images/img_20.png)

### 6.1 Configuration (port 8761)

```properties
spring.application.name=discovery-service
server.port=8761
eureka.client.fetch-registry=false
eureka.client.register-with-eureka=false
```

On désactive `fetch-registry` et `register-with-eureka` car, si on les active, le serveur Eureka va lui-même essayer de s'enregistrer (et de récupérer le registre) auprès d'un autre serveur Eureka, ce qui est inutile ici.

### 6.2 Activation d'Eureka Server

On active Eureka Server avec `@EnableEurekaServer`, sinon cela ne marche pas :

```java
package net.tayebi.discoveryservice;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class DiscoveryServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(DiscoveryServiceApplication.class, args);
    }
}
```

On exécute : c'est bon, l'URL fonctionne : <http://localhost:8761/>

![img_21.png](images/img_21.png)

### 6.3 Enregistrement des microservices

Pour le moment, **aucun service n'est enregistré**. Pour cela, on revient à la configuration de chaque microservice (Customer Service, eBank Service, Gateway) et on **active la découverte** :

```properties
eureka.client.enabled=true
```

* `eureka.client.enabled=true` : « je veux utiliser Eureka pour m'enregistrer et pour découvrir les autres services ».
* `spring.cloud.config.discovery.enabled` concerne uniquement la recherche du **Config Service** via Eureka : on le laisse à `false` tant que le Config Service n'est pas créé.

![img_22.png](images/img_22.png)

---

## 7. Communication Customer Service ↔ eBank Service via OpenFeign

Maintenant, on doit établir une communication entre Customer Service et eBank Service via **OpenFeign**, dans notre **ebank-service**.

### 7.1 Dépendances

Eureka Client (pour la découverte) :

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

Puis on ajoute OpenFeign dans eBank Service :

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

### 7.2 Client Feign `CustomerRestClient`

```java
package net.tayebi.ebankservice.feign;

import net.tayebi.ebankservice.model.Customer;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@FeignClient(name = "customer-service")
public interface CustomerRestClient {

    @GetMapping("/customers/{id}")
    Customer getCustomer(@PathVariable Long id);
}
```

Ici, on envoie une requête avec l'`id`, puis on récupère la réponse et on la stocke dans l'objet `Customer` créé côté eBank Service.

### 7.3 Routage dynamique dans la Gateway

Pour que cela marche, on a besoin de configurer le **système de routage de manière dynamique** : on met la configuration statique du fichier `application.yml` **en commentaire**, puis on crée le bean via la méthode `ReactiveDiscoveryClient` dans la Gateway :

```java
package net.tayebi.gatewayservice;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.ReactiveDiscoveryClient;
import org.springframework.cloud.gateway.discovery.DiscoveryClientRouteDefinitionLocator;
import org.springframework.cloud.gateway.discovery.DiscoveryLocatorProperties;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class GatewayServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(GatewayServiceApplication.class, args);
    }

    @Bean
    DiscoveryClientRouteDefinitionLocator routes(ReactiveDiscoveryClient rdc, DiscoveryLocatorProperties dlp) {
        return new DiscoveryClientRouteDefinitionLocator(rdc, dlp);
    }
}
```

Et on redémarre la Gateway. Désormais, <http://localhost:9999/accounts> ne fonctionne plus :

![img_23.png](images/img_23.png)

Il faut maintenant utiliser le **nom du service** dans l'URL. Par défaut, les services s'enregistrent dans Discovery **en majuscules**, d'où :

<http://localhost:9999/EBANK-SERVICE/accounts>

Et ça marche :

![img_24.png](images/img_24.png)

<http://localhost:9999/CUSTOMER-SERVICE/customers>

![img_25.png](images/img_25.png)

> Astuce : avec `spring.cloud.gateway.discovery.locator.lower-case-service-id=true` (ou la propriété équivalente `...server.webflux.discovery.locator...` selon la version), on peut utiliser les noms en minuscules.

### 7.4 Utilisation du client Feign dans eBank Service

On va dans eBank Service et on essaie de récupérer un customer via les méthodes du client REST.

Pour pouvoir **injecter** le client Feign comme un bean dans notre service, on doit ajouter `@EnableFeignClients` dans la classe principale :

```java
@SpringBootApplication
@EnableFeignClients
public class EbankServiceApplication { ... }
```

`@EnableFeignClients` permet l'**injection** des clients Feign. Ensuite, on modifie le service :

```java
package net.tayebi.ebankservice.services;

import lombok.AllArgsConstructor;
import net.tayebi.ebankservice.entities.BankAccount;
import net.tayebi.ebankservice.feign.CustomerRestClient;
import net.tayebi.ebankservice.repositories.BankAccountRepository;
import org.springframework.stereotype.Service;

import java.util.Date;
import java.util.List;
import java.util.UUID;

@Service
@AllArgsConstructor
public class BankAccountService {

    private BankAccountRepository accountRepository;
    private CustomerRestClient customerRestClient;

    public List<BankAccount> getAllBankAccounts() {
        return accountRepository.findAll();
    }

    public BankAccount getBankAccountById(String id) {
        BankAccount bankAccount = accountRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("Account not found"));
        bankAccount.setCustomer(customerRestClient.getCustomer(bankAccount.getCustomerId()));
        return bankAccount;
    }

    public BankAccount save(BankAccount bankAccount) {
        bankAccount.setId(UUID.randomUUID().toString());
        bankAccount.setCreatedAt(new Date());
        return accountRepository.save(bankAccount);
    }
}
```

On teste OpenFeign : on a créé un client REST de manière **déclarative**. Ça marche bien :

<http://localhost:9999/EBANK-SERVICE/accounts/63123a42-365a-4616-9684-6ba57e741a8c>

![img_26.png](images/img_26.png)

Là, on a le compte avec eBank Service, **avec les informations du customer** obtenues à l'aide de Customer Service.

### 7.5 Règle d'intégrité référentielle

On ne doit **pas pouvoir enregistrer un compte si le customer n'existe pas**. Il revient à nous de gérer les règles d'intégrité référentielle :

```java
public BankAccount save(BankAccount bankAccount) {
    // Vérifie que le customer existe (lève une exception sinon)
    Customer customer = customerRestClient.getCustomer(bankAccount.getCustomerId());
    bankAccount.setId(UUID.randomUUID().toString());
    bankAccount.setCreatedAt(new Date());
    return accountRepository.save(bankAccount);
}
```

> Remarque : avec le circuit breaker de la section suivante, la méthode de repli renvoie un customer « par défaut » ; la vérification ne lèvera donc plus d'exception si Customer Service est arrêté. Pour une vraie règle d'intégrité, il faudrait par exemple tester `customer.getName()` ≠ `"Default name"` ou ne pas appliquer de fallback sur la création.

---

## 8. Tolérance aux pannes avec Resilience4j (Circuit Breaker)

On utilise **Resilience4j** pour résoudre le problème de **tolérance aux pannes**.

On ajoute les dépendances **Resilience4j** et **Circuit Breaker** pour que, si un service n'est pas disponible, l'application ne plante pas :

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

On ajoute `@CircuitBreaker` sur les méthodes qui peuvent générer des exceptions, afin de les **rediriger vers une méthode par défaut** (fallback) :

```java
package net.tayebi.ebankservice.feign;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import net.tayebi.ebankservice.model.Customer;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

@FeignClient(name = "customer-service")
public interface CustomerRestClient {

    @GetMapping("/customers/{id}")
    @CircuitBreaker(name = "customer-service", fallbackMethod = "defaultCustomerMethod")
    Customer getCustomer(@PathVariable Long id);

    default Customer defaultCustomerMethod(Long id, Exception e) {
        return new Customer(id, "Default name", "default@gmail.com");
    }
}
```

> Points de cohérence : le type du paramètre `id` doit être **le même** (`Long`) dans la méthode et dans le fallback, et la méthode de repli doit avoir la même signature + un paramètre `Exception` (en dernier).

**Test :** on arrête Customer Service pour voir ce qui s'affiche.

![img_27.png](images/img_27.png)

Là, on obtient les **valeurs par défaut**, car le service Customer est arrêté.

On le relance, et tout refonctionne normalement :

![img_28.png](images/img_28.png)

---

## 9. Prochaines étapes (partie 1)

* Config Service (configuration centralisée).
* Frontend Angular.
* eBank Chatbot Service avec Spring AI, MCP (Streamable HTTP) et un LLM.
* Intégration de Telegram.


---

# PARTIE 2 : Chatbot avec Spring AI et MCP

# Compte rendu : Projet eBank, Partie 2

## Création du chatbot avec Spring AI et MCP

---

## 1. Création du microservice `ebank-bot` (chatbot-service)

On passe à la création du **chatbot-service** (nommé `ebank-bot`), avec les dépendances suivantes :

| Dépendance | Rôle |
|---|---|
| Spring Web | Exposition de l'API REST du chatbot |
| OpenAI | LLM utilisé (on aurait pu utiliser **Ollama** ou **Gemini**, mais ici on utilise uniquement **OpenAI**) |
| Eureka Discovery Client | Enregistrement auprès du Discovery Service |
| Config Client | Récupération de la configuration |
| Actuator | Monitoring |

![img_29.png](images/img_29.png)

### 1.1 Configuration (`application.properties`)

Pour communiquer avec OpenAI, on a besoin d'une **clé d'API OpenAI** (`api-key`).

```properties
spring.application.name=ebank-bot
server.port=8088

# LLM OpenAI
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.options.model=gpt-4o

# Découverte / configuration
eureka.client.enabled=true
spring.cloud.config.enabled=false
spring.cloud.config.discovery.enabled=false
```

> **Sécurité :** ne jamais écrire la clé d'API directement dans le fichier (ni dans Git). On la lit depuis une **variable d'environnement** (`OPENAI_API_KEY`). Il en va de même pour les tokens Telegram et Discord (voir plus loin).

### 1.2 Premier contrôleur de test

On crée un contrôleur `EbankChatbotController` qui utilise directement un `ChatClient` et on y expose l'endpoint `/chat`.

On ajoute aussi la dépendance **Swagger** (même dépendance que dans la partie 1) :

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.1.1</version>
</dependency>
```

Et voilà, on fait une requête dans l'URL : *« c'est quoi Marrakech »*, et il répond :

<http://localhost:8088/chat?query=c%27quoi%20marakech>

![img_30.png](images/img_30.png)

Test via Swagger : <http://localhost:8088/swagger-ui/index.html#/ebank-chatbot-controller/chat>

**GET `/chat`**

![img_31.png](images/img_31.png)

On a dit « bonjour », et il répond « bonjour, comment puis-je t'aider ? ». C'est bon.

---

## 2. Ajout de la mémoire (Chat Memory)

On teste maintenant un point important : **les LLM sont stateless**, c'est-à-dire **sans mémoire**. Je lui dis mon nom, puis je lui demande plus tard s'il s'en souvient :

![img_32.png](images/img_32.png)

Il répond qu'il ne me connaît pas : il n'y a pas de mémoire.

![img_33.png](images/img_33.png)

C'est ce qu'on va corriger en **injectant `ChatMemory`** :

```java
public EbankChatbotController(ChatClient.Builder chatClient, ChatMemory chatMemory) {
    this.chatClient = chatClient
            .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
            .build();
}
```

Ici, on a construit un agent **avec mémoire**, qui conserve en mémoire les questions et les réponses de la conversation.

On essaie de lui dire « je suis Siham », puis de lui demander « c'est quoi mon nom ? » :

![img_34.png](images/img_34.png)

Il s'en souvient.

---

## 3. Passage au réel : `EbankAIAgent`

Ce qui précède n'était qu'un test. On passe au réel : on crée **`EbankAIAgent`** (l'agent IA) et on laisse le contrôleur ne faire que le relais.

![img_35.png](images/img_35.png)

### 3.1 L'agent `EbankAIAgent`

```java
package net.tayebi.ebankbot.controllers;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.stereotype.Service;

@Service
public class EbankAIAgent {

    private final ChatClient chatClient;

    public EbankAIAgent(ChatClient.Builder chatClient, ChatMemory chatMemory) {
        this.chatClient = chatClient
                .defaultAdvisors(
                        MessageChatMemoryAdvisor.builder(chatMemory).build()
                )
                .build();
    }

    public String chat(String query) {
        return chatClient
                .prompt()
                .user(query)
                .advisors(a -> a.param(
                        ChatMemory.CONVERSATION_ID,
                        "user-1"
                ))
                .call()
                .content();
    }
}
```

> **Remarque :** `"user-1"` est un identifiant de conversation **fixe** : tous les utilisateurs partagent donc la même mémoire. Pour une vraie application, il faudra passer un identifiant par utilisateur (par ex. le `chatId` Telegram ou l'`id` de l'auteur Discord).

### 3.2 Le contrôleur `EbankChatbotController`

```java
package net.tayebi.ebankbot.controllers;

import lombok.AllArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@AllArgsConstructor
public class EbankChatbotController {

    private EbankAIAgent ebankAIAgent;

    @GetMapping("/chat")
    public String chat(
            @RequestParam(name = "query", defaultValue = "Bonjour") String query) {

        return ebankAIAgent.chat(query);
    }
}
```

![img_36.png](images/img_36.png)

Mais **il ne connaît pas encore les données de notre application**.

---

## 4. Exposer les microservices via MCP (côté Customer Service)

On passe à l'utilisation de **MCP** pour **exposer nos microservices** via le protocole MCP.

Dans **customer-service**, on ajoute la dépendance **MCP Server** :

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

Dans `CustomerService`, on utilise les annotations **`@McpTool`** (et `@McpToolParam` pour les paramètres) :

```java
package net.tayebi.customerservice.services;

import net.tayebi.customerservice.entities.Customer;
import net.tayebi.customerservice.repositories.CustomerRepository;
import org.springframework.ai.mcp.annotation.McpTool;
import org.springframework.ai.mcp.annotation.McpToolParam;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class CustomerService {

    private final CustomerRepository customerRepository;

    public CustomerService(CustomerRepository customerRepository) {
        this.customerRepository = customerRepository;
    }

    @McpTool(description = "Get All customers")
    public List<Customer> getAllCustomers() {
        return customerRepository.findAll();
    }

    @McpTool(description = "Find Customer By id")
    public Customer findCustomerById(@McpToolParam(description = "The customer id") Long id) {
        return customerRepository.findById(id)
                .orElseThrow(() -> new RuntimeException(String.format("Customer with id %s not found", id)));
    }

    @McpTool(description = "Save Customer")
    public Customer createCustomer(@McpToolParam(description = "The customer to save(name,email)") Customer customer) {
        return customerRepository.save(customer);
    }
}
```

Ces méthodes sont donc **accessibles via MCP** : n'importe quel agent qui connaît l'adresse de ce service peut utiliser ces **tools**.

### 4.1 Configuration du serveur MCP

Dans la configuration de ce service, on choisit le protocole **Streamable HTTP**, car il permet une **communication bidirectionnelle** entre l'agent et les tools :

```properties
spring.ai.mcp.server.protocol=streamable
```

L'endpoint MCP est exposé par défaut sur **`/mcp`**.

### 4.2 Test avec un client MCP

Si on a un **client MCP**, il peut se connecter automatiquement à ce service (par exemple **Postman** ou **MCP Inspector**).

Pour tester avec l'Inspector (client MCP) :

```bash
npx @modelcontextprotocol/inspector
```

Ou bien avec Postman (meilleur choix). On fera ce test plus tard.

---

## 5. Le chatbot utilise le serveur MCP (client MCP)

On revient vers le chatbot pour voir **comment il va utiliser ce serveur MCP**.

Dans `ebank-bot`, on ajoute la dépendance **MCP Client** :

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-client</artifactId>
</dependency>
```

Puis on configure la connexion :

```properties
spring.ai.mcp.client.streamable-http.connections.customer.url=http://localhost:8056
```

> Par défaut, le serveur MCP est exposé sur l'endpoint `/mcp`, qui est aussi l'endpoint par défaut du client ; on n'a donc pas besoin de l'ajouter à l'URL (sinon, il se configure avec la propriété `...connections.customer.endpoint`).

### 5.1 Charger les tools au démarrage

On dit à notre agent de **charger les tools au démarrage** en injectant un **`ToolCallbackProvider`** dans son constructeur :

```java
public EbankAIAgent(ChatClient.Builder chatClient,
                    ChatMemory chatMemory,
                    ToolCallbackProvider toolCallbackProvider) {
    this.chatClient = chatClient
            .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
            .defaultToolCallbacks(toolCallbackProvider)
            .build();
}
```

### 5.2 Tests

Dans notre endpoint, on demande la liste des clients, et voilà, elle s'affiche, avec la question « Bonjour, tu me donnes la liste des clients ? » :

![img_37.png](images/img_37.png)

Puis : « S'il te plaît, tu me donnes les détails du client 2 ». Ça donne les détails :

![img_38.png](images/img_38.png)

### 5.3 Limiter le champ d'activité (System Prompt)

Si on pose une question hors sujet, il répond quand même, mais **on doit limiter son champ d'activité** :

![img_39.png](images/img_39.png)

On ajoute donc un **prompt système** pour délimiter le champ d'activité :

```java
.defaultSystem("Vous êtes un assistant qui se charge de répondre aux questions " +
        "de l'utilisateur en fonction du contexte fourni. Si aucun contexte " +
        "n'est fourni, répondez avec JE NE SAIS PAS")
```

Voilà, maintenant il répond **« JE NE SAIS PAS »** sur ce qui est hors sujet :

![img_40.png](images/img_40.png)

Et pour la liste des clients, ça répond bien :

![img_41.png](images/img_41.png)

---

## 6. Même chose pour eBank Service (comptes)

On refait la même chose pour les **accounts**.

Dans `ebank-service`, on ajoute la dépendance MCP Server :

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

Puis on passe à l'ajout de nos annotations pour **définir nos tools**.

Dans les propriétés d'ebank-service :

```properties
spring.ai.mcp.server.protocol=streamable
```

Puis on modifie le service :

```java
package net.tayebi.ebankservice.services;

import lombok.AllArgsConstructor;
import net.tayebi.ebankservice.entities.BankAccount;
import net.tayebi.ebankservice.feign.CustomerRestClient;
import net.tayebi.ebankservice.repositories.BankAccountRepository;
import org.springframework.ai.mcp.annotation.McpTool;
import org.springframework.ai.mcp.annotation.McpToolParam;
import org.springframework.stereotype.Service;

import java.util.Date;
import java.util.List;
import java.util.UUID;

@Service
@AllArgsConstructor
public class BankAccountService {

    private BankAccountRepository accountRepository;
    private CustomerRestClient customerRestClient;

    @McpTool(description = "Get All Bank accounts")
    public List<BankAccount> getAllBankAccounts() {
        return accountRepository.findAll();
    }

    @McpTool(description = "Find Account By Id")
    public BankAccount getBankAccountById(@McpToolParam(description = "The account id") String id) {
        BankAccount bankAccount = accountRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("Account not found"));
        bankAccount.setCustomer(customerRestClient.getCustomer(bankAccount.getCustomerId()));
        return bankAccount;
    }

    @McpTool(description = "Save new account")
    public BankAccount save(@McpToolParam(description = "The bank account to save(balance, type, customerId)") BankAccount bankAccount) {
        // Vérifie que le customer existe (lève une exception sinon)
        customerRestClient.getCustomer(bankAccount.getCustomerId());
        bankAccount.setId(UUID.randomUUID().toString());
        bankAccount.setCreatedAt(new Date());
        return accountRepository.save(bankAccount);
    }
}
```

### 6.1 Ajout du second serveur MCP côté chatbot

On va dans notre **ebank-bot** et on ajoute une autre ligne pour l'**autre serveur MCP** :

```properties
spring.ai.mcp.client.streamable-http.connections.ebank.url=http://localhost:8057
```

### 6.2 Tests

On teste dans notre web service. On demande la **liste des comptes** :

![img_42.png](images/img_42.png)

**Liste des comptes du client dont l'id est 1 :**

![img_43.png](images/img_43.png)

**Affichage sous forme de tableau :**

![img_44.png](images/img_44.png)

**Ajouter un nouveau compte** avec les informations : type `SAVING_ACCOUNT`, balance `8000`, customerId `2` :

![img_45.png](images/img_45.png)

Et voilà, le compte est bien ajouté avec succès :

![img_46.png](images/img_46.png)

---

## 7. Test depuis la Gateway

On teste depuis la Gateway : <http://localhost:9999/EBANK-BOT/chat?query=liste%20des%20comptes>

![img_47.png](images/img_47.png)

La réponse s'affiche comme du HTML, alors qu'elle doit être **affichée de manière structurée**. Pour cela, on met :

```java
@GetMapping(value = "/chat", produces = MediaType.TEXT_PLAIN_VALUE)
```

(avec `import org.springframework.http.MediaType;`)

C'est bon, l'affichage est maintenant correct :
<http://localhost:9999/EBANK-BOT/chat?query=liste%20des%20comptes>

![img_48.png](images/img_48.png)

Liste des clients : <http://localhost:9999/EBANK-BOT/chat?query=liste%20des%20clients>

![img_49.png](images/img_49.png)

---

## 8. Applications clientes : Telegram et Discord

Maintenant, on va essayer de permettre la communication avec un **client Telegram** et un **client Discord**, c'est-à-dire communiquer avec mon bot via l'application Telegram ou Discord.

Pour cela, on ajoute les dépendances :

```xml
<dependency>
    <groupId>org.telegram</groupId>
    <artifactId>telegrambots-spring-boot-starter</artifactId>
    <version>6.9.7.1</version>
</dependency>

<dependency>
    <groupId>com.zgamelogic</groupId>
    <artifactId>spring-boot-starter-discord</artifactId>
    <version>5.0.4</version>
</dependency>
```

> Telegram crée un problème avec Eureka (voir section 9). C'est pour cela qu'on commence par **Discord**, puis **Telegram**.

### 8.1 Discord

On crée la classe `DiscordBot`. La méthode annotée `@DiscordMapping` est **invoquée à chaque fois que le client Discord envoie un message**.

Pour éviter de traiter les messages qui viennent du bot lui-même (et donc de traiter beaucoup de messages qui ne viennent pas d'un client Discord), on ignore les messages dont l'auteur est un bot.

```java
package net.tayebi.ebankbot.discord;

import com.zgamelogic.discord.annotations.DiscordController;
import com.zgamelogic.discord.annotations.DiscordMapping;
import lombok.AllArgsConstructor;
import net.dv8tion.jda.api.events.message.MessageReceivedEvent;
import net.tayebi.ebankbot.controllers.EbankAIAgent;

@DiscordController
@AllArgsConstructor
public class DiscordBot {

    private final EbankAIAgent ebankAIAgent;

    @DiscordMapping
    public void perform(MessageReceivedEvent event) {
        // On ignore les messages envoyés par un bot (dont le nôtre)
        if (event.getAuthor().isBot()) return;

        String query = event.getMessage().getContentRaw();
        String response = ebankAIAgent.chat(query);
        event.getChannel().sendMessage(response).queue();
    }
}
```

Voilà notre bot Discord. Pour que cela marche, **il nous faut un token** : on le génère dans le *Discord Developer Portal* (section Bot), puis on le fournit à l'application via une variable d'environnement / propriété du starter (par ex. `discord.token=${DISCORD_TOKEN}`, voir la documentation du starter).

> Dans le portail, il faut aussi activer l'intention **Message Content Intent**, sinon le bot ne peut pas lire le contenu des messages (`getContentRaw()`). Rappel : Discord limite un message à 2000 caractères.

#### Inviter le bot sur un serveur

On génère l'adresse d'invitation, puis on l'ajoute à notre serveur :

<https://discord.com/oauth2/authorize?client_id=1556820640508678228>

![img_50.png](images/img_50.png)

Puis on crée notre serveur :

![img_51.png](images/img_51.png)

Et voilà. On va ensuite dans **OAuth2 → URL Generator**.

Dans **Scopes**, on coche :
- ✅ `bot`

Dans **Bot Permissions**, on coche :
- ✅ View Channels
- ✅ Send Messages
- ✅ Read Message History

On a ce qu'il faut, maintenant on **copie l'URL générée** et on la colle dans une autre page :

![img_71.png](images/img_71.png)

Puis on autorise :

1. Ouvrir cette URL dans le navigateur.
2. Sélectionner son serveur Discord.
3. Cliquer sur **Continuer**, puis **Autoriser**.

![img_75.png](images/img_75.png)

Maintenant, on cherche notre **e-bank-bot** : on le voit, donc on y accède. On lui dit « bonjour », il répond « bonjour, je suis votre assistant bancaire » :

![img_72.png](images/img_72.png)

Je lui dis « donne-moi la liste des clients », il l'affiche bien :

![img_73.png](images/img_73.png)

Après, je lui dis « la liste des comptes », et voilà, il l'affiche bien :

![img_74.png](images/img_74.png)

### 8.2 Telegram

Pour Telegram, on crée notre application dans **BotFather** : on obtient le **nom** et la **clé d'API (token)** du bot.

![img_70.jpeg](images/img_70.jpeg)

> Ce token est un secret : on le stocke dans une variable d'environnement (`TELEGRAM_BOT_TOKEN`) et on le lit avec `telegram.token=${TELEGRAM_BOT_TOKEN}`. Si le token a été exposé (capture d'écran, dépôt Git), il faut le **régénérer** dans BotFather.

Voici le code qu'on a mis :

```java
package net.tayebi.ebankbot.telegram;

import jakarta.annotation.PostConstruct;
import net.tayebi.ebankbot.controllers.EbankAIAgent;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;
import org.telegram.telegrambots.bots.TelegramLongPollingBot;
import org.telegram.telegrambots.meta.TelegramBotsApi;
import org.telegram.telegrambots.meta.api.methods.ActionType;
import org.telegram.telegrambots.meta.api.methods.send.SendChatAction;
import org.telegram.telegrambots.meta.api.methods.send.SendMessage;
import org.telegram.telegrambots.meta.api.objects.Update;
import org.telegram.telegrambots.meta.exceptions.TelegramApiException;
import org.telegram.telegrambots.updatesreceivers.DefaultBotSession;

@Component
public class TelegramBot extends TelegramLongPollingBot {

    private final EbankAIAgent aiAgent;

    public TelegramBot(@Value("${telegram.token}") String telegramBotToken, EbankAIAgent aiAgent) {
        super(telegramBotToken);
        this.aiAgent = aiAgent;
    }

    @Override
    public String getBotUsername() {
        return "e_bank_project1_bot";
    }

    @PostConstruct
    public void registerTelegramBot() {
        try {
            TelegramBotsApi api = new TelegramBotsApi(DefaultBotSession.class);
            api.registerBot(this);
        } catch (TelegramApiException e) {
            throw new RuntimeException(e);
        }
    }

    @Override
    public void onUpdateReceived(Update update) {
        try {
            if (!update.hasMessage() || !update.getMessage().hasText()) return;

            String messageText = update.getMessage().getText();
            Long chatId = update.getMessage().getChatId();

            sendTyping(chatId);

            String answer = aiAgent.chat(messageText);

            sendText(chatId, answer);

        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }

    private void sendTyping(Long chatId) {
        SendChatAction action = new SendChatAction();
        action.setChatId(chatId.toString());
        action.setAction(ActionType.TYPING);
        try {
            execute(action);
        } catch (TelegramApiException e) {
            throw new RuntimeException(e);
        }
    }

    private void sendText(Long chatId, String text) {
        SendMessage message = new SendMessage();
        message.setChatId(chatId.toString());
        message.setText(text);
        try {
            execute(message);
        } catch (TelegramApiException e) {
            throw new RuntimeException(e);
        }
    }
}
```

> Remarque : avec `telegrambots-spring-boot-starter`, les bots déclarés comme `@Component` peuvent déjà être enregistrés automatiquement. Si des conflits d'enregistrement (erreur 409) apparaissent, on garde **un seul** mode d'enregistrement (auto ou `@PostConstruct`).

Et voilà, on passe à tester notre chat Telegram. On lui demande « bonjour », il répond « je ne sais pas » (conforme au prompt système). Puis « liste des clients » : il l'affiche :

![img_69.jpeg](images/img_69.jpeg)

Et voilà, maintenant je lui demande « liste des comptes bancaires » :

![img_68.jpeg](images/img_68.jpeg)

Donc **notre client Telegram marche très bien**.

---

## 9. Conflit entre Telegram et Eureka

Pour éviter le problème de conflit entre Telegram et Eureka (conflit de dépendances Jersey), on ajoute dans la configuration :

```properties
eureka.client.jersey.enabled=false
```

> À vérifier selon la version de Spring Cloud Netflix utilisée (le nom exact de la propriété peut varier).

---

## 10. Prochaines étapes (partie 2)

* Ajout du **frontend Angular** (Partie 3 : frontend Angular avec le client Telegram).
* Ensuite : **sécurité avec Keycloak**, etc.


---

# PARTIE 3 : Frontend Angular

# Projet eBank : Partie 3

## Frontend Angular (comptes, chatbot, Markdown et streaming)

---

## 1. Création du projet Angular

On crée le projet Angular (`ng new <nom-du-projet>`).

![img_52.png](images/img_52.png)

### 1.1 Installation de Bootstrap et Bootstrap Icons

On installe **Bootstrap** :

![img_53.png](images/img_53.png)

On installe **Bootstrap Icons** :

![img_54.png](images/img_54.png)

On fait l'installation via `npm install` :

```bash
npm install bootstrap bootstrap-icons
```

![img_55.png](images/img_55.png)

### 1.2 Import des styles

Puis on importe Bootstrap et Bootstrap Icons dans `src/styles.css` :

```css
/* You can add global styles to this file, and also import other style files */
@import "bootstrap/dist/css/bootstrap.min.css";
@import "bootstrap-icons/font/bootstrap-icons.min.css";
```

### 1.3 Lancement de l'application

On lance l'application avec `ng serve` :

![img_56.png](images/img_56.png)

Voilà l'interface de notre application :

![img_57.png](images/img_57.png)

---

## 2. Template Bootstrap : la barre de navigation (navbar)

On cherche un template Bootstrap simple sur <https://getbootstrap.com/docs/5.0/components/navbar> et voilà le template :

```html
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <div class="container-fluid">
    <a class="navbar-brand" href="#">Navbar</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarSupportedContent">
      <ul class="navbar-nav me-auto mb-2 mb-lg-0">
        <li class="nav-item">
          <a class="nav-link active" aria-current="page" href="#">Home</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" routerLink="/accounts">Accounts</a>
        </li>
        <li class="nav-item dropdown">
          <a class="nav-link dropdown-toggle" href="#" id="navbarDropdown" role="button" data-bs-toggle="dropdown" aria-expanded="false">
            Dropdown
          </a>
          <ul class="dropdown-menu" aria-labelledby="navbarDropdown">
            <li><a class="dropdown-item" href="#">Action</a></li>
            <li><a class="dropdown-item" href="#">Another action</a></li>
            <li><hr class="dropdown-divider"></li>
            <li><a class="dropdown-item" href="#">Something else here</a></li>
          </ul>
        </li>
        <li class="nav-item">
          <a class="nav-link disabled" href="#" tabindex="-1" aria-disabled="true">Disabled</a>
        </li>
      </ul>
      <form class="d-flex">
        <input class="form-control me-2" type="search" placeholder="Search" aria-label="Search">
        <button class="btn btn-outline-success" type="submit">Search</button>
      </form>
    </div>
  </div>
</nav>

<router-outlet></router-outlet>
```

On le met dans `app.html`.

> Pour que `routerLink` fonctionne, il faut importer `RouterLink` (et `RouterOutlet`) dans le tableau `imports` du composant `App`.

### 2.1 Le menu ne marche pas : import du JavaScript de Bootstrap

Là, le menu ne marche pas : il faut **importer le JavaScript de Bootstrap**. Les styles seuls ne suffisent pas pour la liste déroulante et le bouton du menu.

![img_58.png](images/img_58.png)

On ajoute donc ceci dans `angular.json` (section `build → options`) :

```json
"styles": [
  "src/styles.css"
],
"scripts": [
  "node_modules/bootstrap/dist/js/bootstrap.bundle.js"
]
```

Et voilà : le JS est chargé et la navbar marche bien. On redémarre (`ng serve`) et la navbar s'affiche, avec la liste déroulante :

![img_59.png](images/img_59.png)

---

## 3. Le composant `Accounts`

On crée notre composant web avec :

```bash
ng g c accounts
```

![img_60.png](images/img_60.png)

On l'ajoute dans les routes (`app.routes.ts`) :

```ts
{ path: "accounts", component: Accounts },
```

> Les chemins Angular sont **sensibles à la casse** : le `path` doit être `"accounts"` (en minuscules) pour correspondre au `routerLink="/accounts"`.

Et on l'affiche dans la barre de navigation du template :

```html
<a class="nav-link" routerLink="/accounts">Accounts</a>
```

Et voilà, on va voir l'application : ça marche.

![img_61.png](images/img_61.png)

---

## 4. Appel du backend depuis le composant

On passe à démarrer notre backend, puis on écrit dans notre composant :

```ts
import {Component, inject} from '@angular/core';
import {HttpClient} from '@angular/common/http';

@Component({
  selector: 'app-accounts',
  imports: [],
  templateUrl: './accounts.html',
  styleUrl: './accounts.css',
})
export class Accounts {
  private http = inject(HttpClient);
  accounts$ = this.http.get('http://localhost:9999/EBANK-SERVICE/accounts');
}
```

> Les comptes sont gérés par **EBANK-SERVICE** (et non CUSTOMER-SERVICE).
>
> Dans les versions récentes d'Angular (v21), `HttpClient` est disponible par défaut. Dans les versions plus anciennes, il faut déclarer `provideHttpClient()` dans `app.config.ts`. Dans tous les cas, `provideHttpClient(...)` reste nécessaire pour enregistrer un **intercepteur** (voir section 8).

Avec un **Observable**, on ne peut afficher les données que si on s'y **abonne** (*subscribe*), ou avec le pipe `async` dans le template. On précise aussi le type :

```ts
accounts$ = this.http.get<any[]>('http://localhost:9999/EBANK-SERVICE/accounts');
```

On ajoute ceci dans le template `accounts.html` (il faut aussi importer `AsyncPipe` dans le composant) :

```html
<div class="p-3">
  @if (accounts$ | async; as accountList) {
    <table class="table">
      <thead>
        <tr>
          <th>ID</th>
          <th>Balance</th>
          <th>Date</th>
          <th>Type</th>
          <th>CustomerId</th>
        </tr>
      </thead>

      <tbody>
        @for (acc of accountList; track acc.id) {
          <tr>
            <td>{{ acc.id }}</td>
            <td>{{ acc.balance }}</td>
            <td>{{ acc.createdAt }}</td>
            <td>{{ acc.type }}</td>
            <td>{{ acc.customerId }}</td>
          </tr>
        }
      </tbody>
    </table>
  }
</div>
```

---

## 5. Problème CORS

On teste : ça ne marche pas, car il y a un **problème CORS** (*Cross-Origin Resource Sharing*).

C'est-à-dire que notre backend n'autorise pas un frontend qui vient d'un autre nom de domaine (ici le frontend est sur `localhost:4200`, et la Gateway sur `localhost:9999`).

On ajoute donc dans le `application.yml` de la **Gateway** :

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          globalcors:
            cors-configurations:
              '[/**]':
                allowed-origins: "*"
                allowed-methods: "*"
                allowed-headers: "*"
```

> En production, on remplacera `"*"` par l'origine du frontend (par ex. `http://localhost:4200`).

On redémarre la Gateway, et c'est bon : nos comptes s'affichent, ça marche bien.

![img_62.png](images/img_62.png)

---

## 6. Création du modèle

On passe à la création de notre **modèle** avec les deux interfaces `Account` et `AccountList`. Voilà notre modèle :

```ts
export interface Account {
  id?: string,
  balance?: number,
  createdAt?: string,
  type?: string,
  customerId?: number
}

export interface AccountList {
  accounts: Account[]
}
```

![img_63.png](images/img_63.png)

### 6.1 Modèle final avec gestion d'état

On modifie ensuite notre modèle (`account.model.ts`) pour gérer **l'état de la requête** (succès / erreur) : `AccountListState` remplace `AccountList`.

```ts
export interface Account {
  id?: string,
  balance?: number,
  createdAt?: string,
  type?: string,
  customerId?: number
}

export enum RequestStatus {
  SUCCESS = 0,
  ERROR = 1
}

export interface AccountListState {
  accounts?: Account[],
  status?: RequestStatus,
  message?: string
}
```

### 6.2 Composant avec `catchError`

Pour **attraper les erreurs**, on utilise les opérateurs RxJS `map` et `catchError` :

```ts
import {Component, inject} from '@angular/core';
import {HttpClient} from '@angular/common/http';
import {AsyncPipe} from '@angular/common';
import {Account, AccountListState, RequestStatus} from '../model/account.model';
import {catchError, map, Observable, of} from 'rxjs';

@Component({
  selector: 'app-accounts',
  imports: [
    AsyncPipe
  ],
  templateUrl: './accounts.html',
  styleUrl: './accounts.css',
})
export class Accounts {
  private http = inject(HttpClient);

  // Permet d'utiliser l'enum dans le template
  protected readonly RequestStatus = RequestStatus;

  accounts$: Observable<AccountListState> = this.http
    .get<Account[]>('http://localhost:9999/EBANK-SERVICE/accounts')
    .pipe(
      map(resp => ({ accounts: resp, status: RequestStatus.SUCCESS })),
      catchError(err => of({ status: RequestStatus.ERROR, message: err.statusText }))
    );
}
```

Et dans le template :

```html
<div class="p-3">
  @if (accounts$ | async; as state) {
    <table class="table">
      <thead>
        <tr>
          <th>ID</th>
          <th>Balance</th>
          <th>Date</th>
          <th>Type</th>
          <th>CustomerId</th>
        </tr>
      </thead>

      <tbody>
        @for (acc of state.accounts; track acc.id) {
          <tr>
            <td>{{ acc.id }}</td>
            <td>{{ acc.balance }}</td>
            <td>{{ acc.createdAt }}</td>
            <td>{{ acc.type }}</td>
            <td>{{ acc.customerId }}</td>
          </tr>
        }
      </tbody>
    </table>
  }
</div>
```

On démarre, et c'est bon : toute la liste des comptes s'affiche.

![img_64.png](images/img_64.png)

---

## 7. Affichage des erreurs

Comme on a un **état** (`state`), on peut faire :

```html
@if (state.status == RequestStatus.ERROR) {
  <div class="text-danger">
    {{ state.message }}
  </div>
} @else if (state.status == RequestStatus.SUCCESS) {
  <!-- le tableau des comptes -->
}
```

Ainsi, s'il y a une erreur, on affiche le **message d'erreur**. On met notre tableau dans le cas succès, et le `div` d'erreur dans le cas erreur.

On essaie de **simuler une erreur** avec un endpoint erroné :

```ts
'http://localhost:9999/EBANK-SERVICE/act'
```

Et voilà, « Not Found » s'affiche dans le navigateur. On corrige donc notre endpoint (retour à `/accounts`).

![img_65.png](images/img_65.png)

---

## 8. Affichage « loading » (requête en cours) avec un intercepteur

On passe à l'affichage d'un indicateur **« in progress »** pendant que la requête est en cours.

Pour cela, on passe par un **intercepteur HTTP**, et on crée d'abord un service :

```bash
ng g s services/loading
```

On utilise un **signal** de type booléen, avec la valeur par défaut `false`, et on crée une méthode pour modifier le chargement (`setLoading`).

![img_66.png](images/img_66.png)

### 8.1 Le service `LoadingService`

Première version (le nom de la méthode ne correspondait pas à ce qu'elle faisait : `setLoaded()` mettait toujours à `true`) :

```ts
loading = signal<boolean>(false);
public isLoading = this.loading.asReadonly();
public setLoaded() {
  this.loading.set(true);
}
```

On la modifie pour passer la valeur en paramètre :

```ts
import {Injectable, signal} from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class LoadingService {
  loading = signal<boolean>(false);
  public isLoading = this.loading.asReadonly();

  public setLoading(value: boolean) {
    this.loading.set(value);
  }
}
```

> On expose `isLoading` en **public** pour pouvoir l'appeler depuis le template (un membre `private` n'est pas accessible dans le template ; `protected` l'est dans le composant lui-même).

### 8.2 L'intercepteur `loading`

On crée aussi notre intercepteur (`ng g interceptor interceptors/loading`). À chaque fois que j'envoie une requête, elle passe par cet intercepteur. On y injecte notre `LoadingService` :

```ts
const loadingService = inject(LoadingService);
```

Au moment où la requête part, on passe le chargement à `true`. Une fois la réponse arrivée, on laisse passer la réponse et on utilise l'opérateur `finalize` pour repasser à `false` :

```ts
import {HttpInterceptorFn} from '@angular/common/http';
import {inject} from '@angular/core';
import {finalize} from 'rxjs';
import {LoadingService} from '../services/loading';

export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const loadingService = inject(LoadingService);

  loadingService.setLoading(true);

  return next(req).pipe(
    finalize(() => {
      loadingService.setLoading(false);
    })
  );
};
```

On a ainsi un intercepteur qui fait ce travail **une fois pour toute l'application**.

> Remarque : avec un simple booléen, si plusieurs requêtes sont lancées en parallèle, le spinner disparaît dès que la première se termine. Pour un cas plus robuste, on utilise un **compteur** de requêtes en cours.

### 8.3 Enregistrement de l'intercepteur

On ajoute notre intercepteur dans `app.config.ts` pour qu'il fonctionne bien :

```ts
import {ApplicationConfig} from '@angular/core';
import {provideRouter} from '@angular/router';
import {provideHttpClient, withInterceptors} from '@angular/common/http';
import {routes} from './app.routes';
import {loadingInterceptor} from './interceptors/loading-interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(withInterceptors([loadingInterceptor]))
  ]
};
```

(Le nom du fichier de l'intercepteur dépend de ce que génère `ng g interceptor`.)

### 8.4 Le spinner dans le composant

Dans le composant `Accounts`, on injecte le service :

```ts
public loadingService = inject(LoadingService);
```

Puis on ajoute le spinner dans notre `div`, pour le chargement des données :

```html
@if (loadingService.isLoading()) {
  <div class="spinner-border text-primary" role="status">
    <span class="visually-hidden">Loading ...</span>
  </div>
}
```

### 8.5 Test

On essaie de mettre le navigateur en mode réseau lent (**Slow 3G** / **Slow 4G**, dans l'onglet *Network* des outils de développement), et voilà : on voit notre **spinner bleu**.

![img_67.png](images/img_67.png)

![img_68.png](images/img_68.png)

---

## 9. Intégration du chatbot dans Angular

On passe à l'intégration de notre bot. On crée le composant `BotUi` (`ng g c bot-ui`) et on l'ajoute dans les routes :

```ts
{ path: "bot", component: BotUi },
```

Puis on ajoute un lien dans la navbar de `app.html` :

```html
<li class="nav-item">
  <a class="nav-link" routerLink="/bot">ChatBot</a>
</li>
```

![img_69.png](images/img_69.png)

Et voilà notre bot est ajouté dans la page :

![img_70.png](images/img_70.png)

### 9.1 Le template HTML du composant `bot-ui`

On modifie le HTML de notre composant `bot-ui` (champ de saisie + bouton de recherche avec une icône Bootstrap) :

```html
<div class="p-3">

  <div class="card-body">
    <input type="text" class="form-control m-2" style="display: inline; width: 80%">
    <button class="btn btn-primary" style="display: inline">
      <i class="bi bi-search"></i>
    </button>
  </div>

</div>
```

![img_71.png](images/img_71.png)

Et voilà, c'est bon.

### 9.2 La variable `query` et le binding `ngModel`

On déclare la variable `query` dans le fichier TypeScript de notre `BotUi` :

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-bot-ui',
  imports: [],
  templateUrl: './bot-ui.html',
  styleUrl: './bot-ui.css',
})
export class BotUi {
  query: any;
}
```

Puis on fait un **binding via `ngModel`** dans le template de `BotUi` (`[(ngModel)]="query"`, ce qui demande d'importer `FormsModule`). Ensuite, on fera le **streaming**, mais pas pour le moment.

### 9.3 Vérification du bot avec l'URL

Ici, je vérifie à nouveau que mon bot marche : je demande la liste des comptes, et c'est très bien, il les affiche, via l'URL :

<http://localhost:9999/EBANK-BOT/chat?query=donne%20moi%20la%20liste%20des%20comptes%20bancaires>

![img_72.png](images/img_72.png)

### 9.4 Appel du bot avec `HttpClient`

On injecte `HttpClient` dans notre composant bot :

```ts
import {Component, inject} from '@angular/core';
import {FormsModule} from '@angular/forms';
import {HttpClient} from '@angular/common/http';

@Component({
  selector: 'app-bot-ui',
  imports: [
    FormsModule
  ],
  templateUrl: './bot-ui.html',
  styleUrl: './bot-ui.css',
})
export class BotUi {
  query: any;
  http: HttpClient = inject(HttpClient);
}
```

![img_73.png](images/img_73.png)

> Dans cette version (Angular 21), il n'est **pas nécessaire** d'ajouter `HttpClient` dans `app.config.ts` : il est fourni par défaut (sauf pour déclarer des intercepteurs, comme ci-dessus).

On revient au bot : on déclare une réponse sous forme d'**Observable**. Le type est `Observable<any>`, et on utilise le point d'exclamation (`!`) pour ne pas l'initialiser à la déclaration, mais seulement dans la méthode `askAgent()`.

```ts
import {Component, inject} from '@angular/core';
import {FormsModule} from '@angular/forms';
import {HttpClient} from '@angular/common/http';
import {Observable} from 'rxjs';

@Component({
  selector: 'app-bot-ui',
  imports: [
    FormsModule
  ],
  templateUrl: './bot-ui.html',
  styleUrl: './bot-ui.css',
})
export class BotUi {
  query: any;
  http: HttpClient = inject(HttpClient);
  response$!: Observable<any>;

  askAgent() {
    this.response$ = this.http.get("http://localhost:9999/EBANK-BOT/chat?query=" + this.query);
  }
}
```

Et dans la page HTML, dans un `div`, on affiche la réponse :

```html
<div class="card-body">
  @if (response$ | async; as botResponse) {
    {{ botResponse }}
  }
</div>
```

### 9.5 `responseType: 'text'`

On teste : on voit bien la réponse, la liste des comptes :

![img_74.png](images/img_74.png)

Maintenant, on veut que, quand on envoie la requête HTTP, le client sache que la réponse est du **texte** (le backend renvoie `text/plain`) :

```ts
askAgent() {
  this.response$ = this.http.get("http://localhost:9999/EBANK-BOT/chat?query=" + this.query,
    { responseType: 'text' }
  );
}
```

Maintenant, si on tape la question, la réponse s'affiche directement dans la page (plus besoin d'aller dans les outils de développement pour voir la réponse) :

![img_75.png](images/img_75.png)

> **Amélioration :** plutôt que de concaténer la question dans l'URL, on utilise les `params` de `HttpClient`, qui encodent correctement les espaces, accents et caractères spéciaux :
>
> ```ts
> this.http.get("http://localhost:9999/EBANK-BOT/chat", {
>   params: { query: this.query },
>   responseType: 'text'
> });
> ```

---

## 10. Affichage en Markdown (ngx-markdown)

La réponse du bot est du **Markdown** (tableaux, listes…). On installe donc la dépendance :

```bash
npm i ngx-markdown
```

(selon la version, la bibliothèque `marked` peut devoir être installée aussi : `npm i marked`.)

Et dans la configuration (`app.config.ts`), on ajoute `provideMarkdown()` :

![img_76.png](images/img_76.png)

![img_77.png](images/img_77.png)

```ts
providers: [
  provideRouter(routes),
  provideHttpClient(withInterceptors([loadingInterceptor])),
  provideMarkdown()
]
```

On importe `MarkdownComponent` dans les `imports` du composant `BotUi`, et on l'utilise dans le HTML du composant bot :

```html
<markdown [data]="botResponse">

</markdown>
```

Et on teste : on demande « Donne-moi la liste des comptes bancaires » :

![img_78.png](images/img_78.png)

Puis « Donne-moi la liste des clients ». Ça marche très bien :

![img_79.png](images/img_79.png)

On demande aussi : « Donne-moi la liste des comptes bancaires sous forme d'un tableau » :

![img_80.png](images/img_80.png)

« Donne-moi la liste des comptes bancaires du client Imane sous forme d'un tableau » :

![img_81.png](images/img_81.png)

On veut aussi **ajouter un compte** : « Ajoute un compte bancaire avec balance=3400 de type current account et pour customer c'est Siham ». C'est bon, ça ajoute très bien :

![img_82.png](images/img_82.png)

Pour vérifier, on affiche tous les comptes de Siham pour voir s'il a été ajouté : « Donne-moi la liste des comptes bancaires de Siham sous forme de tableau ». Et voilà, on le voit bien ici :

![img_83.png](images/img_83.png)

---

## 11. Spinner dans le chatbot

On ajoute aussi le **spinner « en cours »** pour le cas où la réponse n'est pas encore prête, comme dans le cas des accounts avant :

```html
@if (loadingService.isLoading()) {
  <div class="spinner-border text-primary" role="status">
    <span class="visually-hidden">Loading ...</span>
  </div>
}
```

Mais on injecte donc le service dans notre `bot-ui.ts` :

```ts
loadingService = inject(LoadingService);
```

On teste, et voilà : le spinner s'affiche en attendant la réponse :

![img_84.png](images/img_84.png)

---

## 12. Streaming de la réponse

Maintenant, si on fait un chatbot, on aura besoin du **streaming** : dès qu'un morceau de la réponse arrive, on l'affiche, sans attendre que toute la réponse soit prête.

### 12.1 Côté backend (`ebank-bot`)

Pour faire ce streaming, on va dans `ebank-bot` pour ajouter un nouvel endpoint `/chat-streaming`. Au lieu de retourner un `String`, on retourne un **`Flux<String>`**.

On ajoute ceci dans l'agent (`EbankAIAgent`) :

```java
public Flux<String> chatStream(String query) {
    return chatClient
            .prompt()
            .user(query)
            .advisors(a -> a.param(
                    ChatMemory.CONVERSATION_ID,
                    "user-1"
            ))
            .stream()
            .content();
}
```

Et ceci dans le contrôleur :

```java
@GetMapping(value = "/chat-streaming", produces = MediaType.TEXT_PLAIN_VALUE)
public Flux<String> chatStreaming(
        @RequestParam(name = "query", defaultValue = "Bonjour") String query) {

    return ebankAIAgent.chatStream(query);
}
```

(imports : `reactor.core.publisher.Flux` et `org.springframework.http.MediaType`.)

On redémarre le bot. Et voilà, nos comptes s'affichent en mode streaming :

![img_85.png](images/img_85.png)

![img_86.png](images/img_86.png)

### 12.2 Côté Angular

Maintenant, comment faire ce streaming dans Angular ? On crée, dans la partie bot, une méthode `askAgentStream()` avec un `pipe` : à chaque événement qui arrive, on utilise `map`.

La requête est configurée avec `observe: 'events'` et `reportProgress: true` pour recevoir les événements de progression du téléchargement :

```ts
import {Component, inject} from '@angular/core';
import {FormsModule} from '@angular/forms';
import {HttpClient, HttpDownloadProgressEvent, HttpEventType} from '@angular/common/http';
import {map, Observable} from 'rxjs';
import {MarkdownComponent} from 'ngx-markdown';
import {LoadingService} from '../services/loading';

@Component({
  selector: 'app-bot-ui',
  imports: [FormsModule, MarkdownComponent, AsyncPipe],
  templateUrl: './bot-ui.html',
  styleUrl: './bot-ui.css',
})
export class BotUi {
  query: string = '';
  private http = inject(HttpClient);
  loadingService = inject(LoadingService);
  response$!: Observable<any>;

  askAgentStream() {
    this.response$ = this.http.get("http://localhost:9999/EBANK-BOT/chat-streaming", {
      params: { query: this.query },
      responseType: 'text',
      observe: 'events',
      reportProgress: true
    }).pipe(
      map(event => {
        switch (event.type) {
          case HttpEventType.Sent:
            return { type: 'Sent' };
          case HttpEventType.DownloadProgress:
            return { type: 'Response', content: (event as HttpDownloadProgressEvent).partialText };
          case HttpEventType.Response:
            return { type: 'Response', content: event.body };
          default:
            return { type: 'Other', data: event };
        }
      })
    );
  }
}
```

(`AsyncPipe` s'importe depuis `@angular/common`.)

Et dans le HTML, on appelle `askAgentStream()` :

```html
<button (click)="askAgentStream()" class="btn btn-primary" style="display: inline">
  <i class="bi bi-search"></i>
</button>
```

On teste donc : voilà, ça marche en streaming, la réponse s'affiche en temps réel :

![img_87.png](images/img_87.png)

Dans le template, on affiche les événements de type `Response` avec le composant Markdown :

```html
<div class="card-body">
  @if (response$ | async; as resp) {
    @if (resp.type == 'Response') {
      <markdown [data]="resp.content"></markdown>
    }
  }
</div>
```

Et on met `reportProgress: true` dans les options de la requête (déjà fait ci-dessus). On teste, et voilà, ça s'affiche en mode streaming :

![img_88.png](images/img_88.png)

On teste avec « liste des comptes bancaires sous forme de tableau avec bordure » : c'est bon, le tableau s'affiche en streaming :

![img_89.png](images/img_89.png)


---

# ANNEXE : Récapitulatifs des corrections apportées

Ces tableaux reprennent les corrections faites à chaque version d'origine de la documentation.

## A. Corrections de la partie 1

| # | Endroit | Erreur dans la version d'origine | Correction |
|---|---|---|---|
| 1 | `CustomerRepository`, `CustomerRestController` | Imports inutiles (`Entity`, `Id`, `GeneratedValue`, `lombok.*`, `CustomerRepository`) | Imports supprimés |
| 2 | `application.properties` (Customer) | `spring.application.name` en double | Une seule occurrence |
| 3 | `BankAccount` | Annotation `@Entity` **manquante** (JPA ne la persistait pas) | Ajout de `@Entity` |
| 4 | `BankAccount` | `@Builder` manquant alors que `BankAccount.builder()` est utilisé | Ajout de `@Builder` |
| 5 | `BankAccount.customerId` | Type `long` alors que `Customer.id` est `Long` | Uniformisé en `Long` |
| 6 | `CommandLineRunner` (eBank) | Accolade fermante manquante (code qui ne compile pas) et espace avant `.type (` | Accolades corrigées |
| 7 | `CommandLineRunner` (eBank) | Valeurs incohérentes `"CURRENT-ACCOUNT"` / `"SAVING_ACCOUNT"` | `CURRENT_ACCOUNT` / `SAVING_ACCOUNT` |
| 8 | `application.properties` (eBank) | `spring.cloud.discovery.enabled` (propriété inexistante) | `spring.cloud.config.discovery.enabled` |
| 9 | `application.properties` (eBank) | Pas d'URL de datasource explicite | Ajout de `spring.datasource.url=jdbc:h2:mem:accounts-db` |
| 10 | YAML de la Gateway | Indentation cassée, espaces dans `Path= /customers/**` | YAML valide et `Path=/customers/**` |
| 11 | `GatewayServiceApplication` | Imports erronés/inutiles (`com.netflix.discovery.DiscoveryClient`, `ServerProperties`) | Supprimés |
| 12 | Config de découverte | Commentaires `//` dans un `.properties` (invalide) et rôle de `spring.cloud.config.discovery.enabled` mal décrit | Explications déplacées dans le texte ; seul `eureka.client.enabled=true` sert à l'enregistrement |
| 13 | `CustomerRestClient` | `@PathVariable int id` puis `long id` (types incohérents avec `Long`) | `@PathVariable Long id` partout |
| 14 | Fallback Resilience4j | Signature `(Exception e, Long id)` incompatible avec `long id` ; ordre des paramètres inversé | Signature `(Long id, Exception e)` cohérente avec la méthode |
| 15 | Dépendances Resilience4j | Dépendances non précisées | Ajout de `spring-cloud-starter-circuitbreaker-resilience4j` et `spring-boot-starter-aop` |
| 16 | `BankAccountService.save` | `try/catch` qui relance la même exception (inutile) et variable `customer` non utilisée | Simplifié, avec remarque sur l'interaction avec le fallback |
| 17 | `@EnableFeignClients` | Mentionné mais absent du code | Ajouté dans la classe principale d'eBank Service |
| 18 | Orthographe / formulation | Nombreuses fautes de frappe (« rouage », « sevrice », « cre »…) | Texte reformulé et corrigé |

## B. Corrections de la partie 2

| # | Endroit | Erreur dans la version d'origine | Correction |
|---|---|---|---|
| 1 | Config `ebank-bot` | `spring.cloud.discovery.enabled=true` (propriété qui n'active pas Eureka) | `eureka.client.enabled=true` + `spring.cloud.config.discovery.enabled=false` |
| 2 | Config `ebank-bot` | `server.port=8088` oublié au milieu du texte ; clé OpenAI jamais mentionnée dans la config | Regroupé dans `application.properties`, `spring.ai.openai.api-key=${OPENAI_API_KEY}` |
| 3 | Secrets | Tokens/clés à ne pas mettre en clair | Utilisation de variables d'environnement (OpenAI, Telegram, Discord) |
| 4 | `EbankAIAgent` | Imports inutiles (`GetMapping`, `RequestParam`, `RestController`) | Supprimés |
| 5 | `EbankAIAgent` | `ToolCallbackProvider` mentionné dans le texte mais absent du code | Ajouté (`defaultToolCallbacks(toolCallbackProvider)`) |
| 6 | `EbankAIAgent` | Prompt système : « Vous un assistant… » (verbe manquant) | « Vous êtes un assistant… » |
| 7 | `EbankChatbotController` | `import lombok.AllArgsConstructor` manquant, imports inutiles | Import ajouté, imports inutiles supprimés |
| 8 | `EbankChatbotController` | `MediaType` utilisé sans import | `import org.springframework.http.MediaType;` |
| 9 | `EbankAIAgent` | `"user-1"` identique pour tous les utilisateurs (mémoire partagée) | Remarque ajoutée (identifiant par utilisateur recommandé) |
| 10 | MCP Inspector | Commande `npx run @modelcontextprotocol/inspector` incorrecte | `npx @modelcontextprotocol/inspector` |
| 11 | Config client MCP | URL avec `/mcp` alors que `/mcp` est l'endpoint par défaut ajouté automatiquement | `http://localhost:8056` et `http://localhost:8057` |
| 12 | Dépendances MCP | Dépendances `mcp-client` et `mcp-server` du `customer-service` non précisées | Ajoutées |
| 13 | `BankAccountService.save` | `try/catch` qui relance la même exception, variable `customer` inutilisée, import `Autowired` et `Customer` inutiles | Simplifié, imports nettoyés |
| 14 | Test d'ajout de compte | Type écrit `saving_account` alors que la valeur en base est `SAVING_ACCOUNT` | Valeur uniformisée `SAVING_ACCOUNT` |
| 15 | `TelegramBot` | Champ `@Value` redondant avec le constructeur, imports inutiles (`UserMessage`, `Prompt`) | Champ et imports supprimés |
| 16 | `TelegramBot` | Risque de double enregistrement (starter + `@PostConstruct`) | Remarque ajoutée |
| 17 | `DiscordBot` | `@DiscordController` absent, `EbankAIAgent` jamais injecté (restait `null`), `System.out.println` de debug | `@DiscordController` + `@AllArgsConstructor`, `println` retiré |
| 18 | Discord | Message Content Intent et limite de 2000 caractères non mentionnés | Remarque ajoutée |
| 19 | Conflit Telegram/Eureka | Propriété écrite `eurekpipa.client.jersey.enabled` (faute de frappe) | `eureka.client.jersey.enabled=false` |
| 20 | Orthographe / formulation | Nombreuses fautes de frappe et phrases à moitié copiées (« BotFather », « Streamable HTTP », etc.) | Texte reformulé et corrigé |

## C. Corrections de la partie 3

| # | Endroit | Erreur dans la version d'origine | Correction |
|---|---|---|---|
| 1 | Image `img_52` | Crochets parasites autour du lien image | Lien image corrigé |
| 2 | `angular.json` | Emplacement peu clair | Précisé : `build → options` (`styles` + `scripts`) |
| 3 | Navbar | `RouterLink` / `RouterOutlet` à importer non mentionnés | Remarque ajoutée |
| 4 | Commande | `ng g c accoutns` (faute de frappe) | `ng g c accounts` |
| 5 | Route | `path: "Accounts"` alors que `routerLink="/accounts"` (Angular est sensible à la casse) | `path: "accounts"` |
| 6 | Premier appel HTTP | URL `CUSTOMER-SERVICE/accounts` alors que les comptes sont dans EBANK-SERVICE | `EBANK-SERVICE/accounts` |
| 7 | Composant | `AsyncPipe` non importé dans la première version | Ajouté à `imports` |
| 8 | Gateway YAML (CORS) | Indentation cassée | YAML valide ; remarque sur `"*"` en production |
| 9 | Appel HTTP | `get<Observable<AccountListState>>(...)` (mauvais type) | `get<Account[]>(...)` + `map` vers `AccountListState` |
| 10 | `catchError` | `errorMessage` alors que l'interface déclare `message` ; paramètre `caught` inutile | `message: err.statusText` |
| 11 | Template | `RequestStatus` utilisé dans le template sans être exposé par le composant | `protected readonly RequestStatus = RequestStatus;` |
| 12 | Template | `track acc` (suit l'objet entier) | `track acc.id` |
| 13 | `LoadingService` | `setLoaded()` mettait toujours `true` | `setLoading(value: boolean)` |
| 14 | Intercepteur | Enregistrement dans `app.config.ts` non montré | `provideHttpClient(withInterceptors([...]))` |
| 15 | Spinner | Accès à `isLoading` impossible depuis le template | Service injecté en `public` dans le composant |
| 16 | Spinner | Booléen unique fragile avec plusieurs requêtes simultanées | Remarque ajoutée (compteur de requêtes) |
| 17 | `BotUi` | Variable `askAgent: any;` laissée dans une version intermédiaire (méthode et propriété du même nom) | Supprimée, `askAgent()` est une vraie méthode |
| 18 | `BotUi` | Question concaténée dans l'URL (`"...?query=" + this.query`), mal encodée avec espaces/accents/`&` | Utilisation de `params: { query: this.query }` |
| 19 | Template `bot-ui` | `ngModel` et `(click)` non montrés dans le HTML | Binding `[(ngModel)]="query"` et `(click)` précisés |
| 20 | Template streaming | Faute de frappe `'Respponse'` : la condition n'était jamais vraie | `'Response'` |
| 21 | Streaming | `reportProgress` ajouté seulement à la fin | Inclus dès la déclaration de la requête |
| 22 | Markdown | `MarkdownComponent` à importer dans le composant non mentionné | Ajouté aux `imports` |
| 23 | Streaming backend | Imports `Flux` / `MediaType` non mentionnés | Ajoutés |
| 24 | `EbankAIAgent.chatStream` | `"user-1"` identique pour tous les utilisateurs (mémoire partagée) | Remarque conservée côté partie 2 (identifiant par utilisateur recommandé) |
| 25 | `HttpClient` | Il fallait `provideHttpClient()` dans les anciennes versions | Précisé : inutile par défaut en Angular 21, sauf pour les intercepteurs |
| 26 | Images | Les noms `img_68` à `img_75` sont réutilisés dans les parties 2 et 3 (même nom de fichier) | Utiliser des noms uniques (ex. `partie3_img_68.png`) pour éviter les écrasements |
| 27 | Orthographe / formulation | Nombreuses fautes de frappe et phrases incomplètes (« ngmodel », « streming », « intecepetoer »…) | Texte reformulé et corrigé |

---

## Conclusion générale

Ce projet a permis de construire une architecture microservices complète pour l'application eBank :

* **Partie 1** : deux microservices métier (clients et comptes), une API Gateway, un serveur de découverte Eureka, une communication synchrone via OpenFeign, et une tolérance aux pannes avec Resilience4j.
* **Partie 2** : un chatbot basé sur Spring AI et OpenAI, capable de dialoguer avec les services grâce à MCP (Streamable HTTP), avec une mémoire de conversation, accessible depuis Discord et Telegram.
* **Partie 3** : un frontend Angular qui affiche les comptes, gère les erreurs et l'état de chargement grâce à un intercepteur, et propose une interface de chat avec affichage Markdown et streaming des réponses.

**Pistes d'amélioration :** configuration centralisée (Config Service), sécurité avec Keycloak, identifiant de conversation par utilisateur pour la mémoire du chatbot, DTO pour séparer les entités des réponses JSON, et renommage des captures pour éviter les doublons de noms.
