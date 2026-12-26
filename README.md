# seed4jpetclinic

**How do you let an AI write code without losing the architecture?** In this repository, Claude rewrote Petclinic from [a one-page spec](agent/evals/samples/2-intermediate/03-veterinary-clinic-en.md), within a framework set up before the first line of business code.

![An owner's page with their pets and visits](documentation/images/petclinic.png)

- **The foundation:** [Seed4J](https://github.com/seed4j/seed4j) generates the technical part, with Spring Boot 4.1, Java 25, Vue and PostgreSQL.
- **The guardrails:** a hexagonal architecture, [instructions for the agent](.agents/context.md) and [ArchUnit tests](src/test/java/com/petclinic/HexagonalArchTest.java) that fail if the domain depends on the framework.
- **The business code:** the agent writes owners, pets, visits and vets. The rules live [in the domain](src/main/java/com/petclinic/owner/domain/Owner.java): an owner cannot have two pets with the same name, and "Rex" and "rex" count as the same.
- **What I did:** choosing the foundation and the architecture, then steering Claude with [my Claude Code plugin](https://github.com/vmartowicz/vmz-seed4j-plugin). It is a personal, experimental plugin, not a product of the Seed4J team. I also contributed [the `ai-context` module](https://github.com/seed4j/seed4j/pull/14832) to Seed4J, which generates instructions for agents.
- **Same domain, other architectures:** [JHipster monolith](https://github.com/vmartowicz/vmz-jhipster-petclinic) and [microservices](https://github.com/vmartowicz/vmz-jhipster-petclinic-microservices).

I am Vincent Martowicz, a freelance Java developer and architect based in Bordeaux, France. [Website](https://www.vincent-martowicz.fr/) · [Malt](https://www.malt.fr/profile/vmartowicz) · [LinkedIn](https://www.linkedin.com/in/vincentmartowicz/)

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
