# Agent Guidance

## Mandatory checklist

- [ ] Lint: review style and run any configured lint checks.
- [ ] Build: `cd socops && ./mvnw clean package`
- [ ] Test: `cd socops && ./mvnw test`

## Project and conventions

- Run Maven from `socops/`; start with `cd socops && ./mvnw spring-boot:run`.
- `BingoRestController` serves `/` and `/api/bingo/fresh-board`.
- `BoardAssembler` owns pure board, toggle, and winning-streak logic; keep it independent of Spring.
- Records are in `socops/src/main/java/com/socops/model/`; prompts are in `data/IcebreakerPrompts.java`.
- Keep Thymeleaf rendering, inline vanilla JavaScript, and CSS utilities unless extraction is required.
- Prefer small educational changes, immutable records, and static pure helpers.
- Add backend tests under `socops/src/test/java/`; do not add persistence, sessions, or frameworks without a requirement.
- Before shared UI styling, read [.github/instructions/css-utilities.instructions.md](.github/instructions/css-utilities.instructions.md) and [.github/instructions/frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md).
- Do not commit generated `socops/target/`; use [README.md](README.md) and [workshop/GUIDE.md](workshop/GUIDE.md) for documentation.