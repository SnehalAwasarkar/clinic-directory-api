# clinic-directory-api

Deliberately bare Spring Boot skeleton — a companion service to `clinic-api`, created with **zero domain code on purpose**. It exists to test whether a single story can correctly generate, commit, and push changes across two separate, pre-existing repos in one pass — not to be a real feature yet.

No database, no entities, no endpoints beyond what Spring Boot gives you for free. The first thing meant to be added here is via a story (e.g. `GET /api/version`), not by hand.

## Run

```
mvn spring-boot:run
```

Listens on `http://localhost:4007`.

## Tests

```
mvn test
```

Just a context-load smoke test — there's nothing else here yet.
