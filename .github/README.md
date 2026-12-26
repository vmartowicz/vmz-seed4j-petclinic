# Petclinic: hexagonal architecture with Seed4J

**How do you let an AI write code without losing the architecture?** In this repository, Claude rewrote Petclinic from [a one-page spec](../agent/evals/samples/2-intermediate/03-veterinary-clinic-en.md), within a framework set up before the first line of business code.

![An owner's page with their pets and visits](images/petclinic.png)

- **The foundation:** [Seed4J](https://github.com/seed4j/seed4j) generates the technical part, with Spring Boot 4.1, Java 25, Vue and PostgreSQL.
- **The guardrails:** a hexagonal architecture, [instructions for the agent](../.agents/context.md) and [ArchUnit tests](../src/test/java/com/petclinic/HexagonalArchTest.java) that fail if the domain depends on the framework.
- **The business code:** the agent writes owners, pets, visits and vets. The rules live [in the domain](../src/main/java/com/petclinic/owner/domain/Owner.java): an owner cannot have two pets with the same name, and "Rex" and "rex" count as the same.
- **What I did:** choosing the foundation and the architecture, then steering Claude with [my Claude Code plugin](https://github.com/vmartowicz/vmz-seed4j-plugin). It is a personal, experimental plugin, not a product of the Seed4J team. I also contributed [the `ai-context` module](https://github.com/seed4j/seed4j/pull/14832) to Seed4J, which generates instructions for agents.
- **Same domain, other architectures:** [JHipster monolith](https://github.com/vmartowicz/vmz-jhipster-petclinic) and [microservices](https://github.com/vmartowicz/vmz-jhipster-petclinic-microservices).

To run the project, see the [setup instructions](../README.md).

I am Vincent Martowicz, a freelance Java developer and architect based in Bordeaux, France. [Website](https://www.vincent-martowicz.fr/) · [Malt](https://www.malt.fr/profile/vmartowicz) · [LinkedIn](https://www.linkedin.com/in/vincentmartowicz/)
