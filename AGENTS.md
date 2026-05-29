# AGENTS.md

## Mandatory Development Checklist

Complete all items before finishing any code change (run from [socops](socops)):

- [ ] Lint: `.\\mvnw.cmd -q checkstyle:check` (or `./mvnw -q checkstyle:check`)
- [ ] Build: `.\\mvnw.cmd clean package` (or `./mvnw clean package`)
- [ ] Test: `.\\mvnw.cmd test` (or `./mvnw test`)

## Project Scope

- Main app module: [socops](socops)
- Stack: Java 21, Spring Boot 3.4, Thymeleaf, Maven Wrapper
- Docs/lab assets: [docs](docs), [workshop](workshop)

## Key References

- Project overview: [README.md](README.md)
- Lab guide: [workshop/GUIDE.md](workshop/GUIDE.md)
- Contribution policy: [CONTRIBUTING.md](CONTRIBUTING.md)

## Architecture Map

- Entry: [socops/src/main/java/com/socops/SocOpsApplication.java](socops/src/main/java/com/socops/SocOpsApplication.java)
- Web route/API: [socops/src/main/java/com/socops/web/BingoRestController.java](socops/src/main/java/com/socops/web/BingoRestController.java)
- Core board logic: [socops/src/main/java/com/socops/service/BoardAssembler.java](socops/src/main/java/com/socops/service/BoardAssembler.java)
- UI template: [socops/src/main/resources/templates/game.html](socops/src/main/resources/templates/game.html)
- Utility CSS: [socops/src/main/resources/static/css/app.css](socops/src/main/resources/static/css/app.css)
- Service tests: [socops/src/test/java/com/socops/service/BoardAssemblerTests.java](socops/src/test/java/com/socops/service/BoardAssemblerTests.java)

## Conventions

- Keep game rules in Java service logic; mirror in client JS only for UI responsiveness.
- Keep `BoardAssembler` as static/pure logic unless architecture intentionally changes.
- Preserve current 5x5 assumptions unless requirements explicitly change.
- Extend utility classes in [socops/src/main/resources/static/css/app.css](socops/src/main/resources/static/css/app.css) instead of adding large inline styles.

## Existing Customizations

- Agents: [.github/agents](.github/agents)
- Frontend design instruction: [.github/instructions/frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md)
- CSS utility instruction: [.github/instructions/css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md)
- Prompt workflows: [.github/prompts](.github/prompts)

## Pitfalls

- Run Maven wrapper with working directory set to [socops](socops); repo-root wrapper calls can fail.
- Java 21 is required by [socops/pom.xml](socops/pom.xml).
- On Windows PowerShell, do not use `cd socops && ...`; use task `options.cwd` or separate commands.