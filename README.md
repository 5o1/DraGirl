# DraGirl

DraGirl is the Codex side of [DraTamer](https://github.com/5o1/DraTamer), a workflow in which Claude delegates work to Codex and verifies the results. Codex reviews the task brief before executing it and can ask Claude to resolve material problems.

![A white-haired dragon girl carrying a stack of books in a sunlit library](assets/illustration.png)

## How it works

- **Review the brief.** Check the proposed design against the user's objective. Find contradictory instructions, excessive safeguards, and checks that could block valid work or accept an invalid result.
- **Ask Claude early.** Describe the discrepancy, its consequence, and the decision needed. Continue independent work while the affected step waits for a ruling.
- **Execute and report.** Follow the agreed brief and give Claude evidence it can verify. Apply the same review to consequential rulings when the session resumes.

See [the skill](skills/dragirl/SKILL.md) for the full instructions.

## Install

Clone the repository and link the skill into Codex's user-level skills directory.

```bash
git clone https://github.com/5o1/DraGirl.git
mkdir -p ~/.agents/skills
ln -s "$PWD/DraGirl/skills/dragirl" ~/.agents/skills/dragirl
```

Put the following line at the start of each DraTamer task brief and resume ruling sent to Codex.

```text
This turn is delegated by DraTamer. Read and apply $dragirl before proceeding.
```

## License

[MIT](LICENSE) © 2026 5o1
