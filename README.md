# seed4jpetclinic

**Comment laisser une IA écrire du code sans perdre l'architecture ?** Dans ce dépôt, Claude a réécrit Petclinic à partir d'[une spec d'une page](agent/evals/samples/2-intermediate/03-clinique-veterinaire-fr.md), dans un cadre posé avant la première ligne de code métier.

![Fiche d'un propriétaire avec ses animaux et leurs visites](documentation/images/petclinic.png)

- **Le socle :** [Seed4J](https://github.com/seed4j/seed4j) génère la partie technique, avec Spring Boot 4.1, Java 25, Vue et PostgreSQL.
- **Le cadre :** une architecture hexagonale, des [consignes pour l'agent](.agents/context.md) et des [tests ArchUnit](src/test/java/com/petclinic/HexagonalArchTest.java) qui échouent si le domaine dépend du framework.
- **Le métier :** l'agent écrit les propriétaires, les animaux, les visites et les vétérinaires. Les règles sont [dans le domaine](src/main/java/com/petclinic/owner/domain/Owner.java) : un propriétaire ne peut pas avoir deux animaux du même nom, « Rex » et « rex » compris.
- **Ce que j'ai fait :** choisir le socle et l'architecture, puis piloter Claude avec [mon plugin Claude Code](https://github.com/vmartowicz/vmz-seed4j-plugin). Ce plugin est personnel et expérimental, ce n'est pas un produit de l'équipe Seed4J. J'ai aussi contribué à Seed4J [le module `ai-context`](https://github.com/seed4j/seed4j/pull/14832), qui génère des consignes pour les agents.
- **Le même domaine, autrement :** en [monolithe JHipster](https://github.com/vmartowicz/vmz-jhipster-petclinic) et en [microservices](https://github.com/vmartowicz/vmz-jhipster-petclinic-microservices).

Je suis Vincent Martowicz, développeur et architecte Java freelance à Bordeaux. [Mon site](https://www.vincent-martowicz.fr/) · [Malt](https://www.malt.fr/profile/vmartowicz) · [LinkedIn](https://www.linkedin.com/in/vincentmartowicz/)

---

## Prerequisites

### Java

You need to have Java 25:

- [JDK 25](https://openjdk.java.net/projects/jdk/25/)

### Node.js and NPM

Before you can build this project, you must install and configure the following dependencies on your machine:

[Node.js](https://nodejs.org/): We use Node to run a development web server and build the project.
Depending on your system, you can install Node either from source or as a pre-packaged bundle.

After installing Node, you should be able to run the following command to install development tools.
You will only need to run this command when dependencies change in [package.json](package.json).

```
npm install
```

## Local environment

- [Local server](http://localhost:8080)
- [Local API doc](http://localhost:8080/swagger-ui.html)

<!-- seed4j-needle-localEnvironment -->

## Start up

```bash
./mvnw
```

```bash
docker compose -f src/main/docker/postgresql.yml up -d
```

<!-- seed4j-needle-startupCommand -->

## Documentation

- [Hexagonal architecture](documentation/hexagonal-architecture.md)
- [Front hexagonal architecture](documentation/front-hexagonal-architecture.md)
- [Package types](documentation/package-types.md)
- [Assertions](documentation/assertions.md)
- [sonar](documentation/sonar.md)
- [Vue](documentation/vue.md)
- [PostgreSQL](documentation/postgresql.md)
- [Logs Spy](documentation/logs-spy.md)
- [Dev tools](documentation/dev-tools.md)
- [CORS configuration](documentation/cors-configuration.md)
- [Cucumber](documentation/cucumber.md)
- [Kipe authorization](documentation/kipe-authorization.md)
- [Kipe expression](documentation/kipe-expression.md)
- [Cucumber authentication](documentation/cucumber-authentication.md)
- [Sample](documentation/sample.md)

<!-- seed4j-needle-documentation -->
