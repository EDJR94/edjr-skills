# edjr-skills

Skills do Edilson Santos Jr. Cada pasta é uma skill: um arquivo `SKILL.md` que o agente segue.

A pessoa copia a pasta para o agente que ela usa e pede em português.

| Skill | O que faz |
| --- | --- |
| [arrumar-linkedin](arrumar-linkedin/) | A pessoa grava a história e a skill monta o LinkedIn para o cargo que ela quer, no Chrome que ela já deixou logado. |

## Instalar uma skill

Claude Code:

```bash
git clone https://github.com/EDJR94/edjr-skills.git
mkdir -p ~/.claude/skills
cp -R edjr-skills/arrumar-linkedin ~/.claude/skills/
```

Cursor, na pasta de skills pessoais:

```bash
git clone https://github.com/EDJR94/edjr-skills.git
mkdir -p ~/.cursor/skills
cp -R edjr-skills/arrumar-linkedin ~/.cursor/skills/
```

Abra um chat novo e peça para usar a skill `arrumar-linkedin`. O agente precisa conseguir dirigir o Google Chrome da pessoa, já logado no LinkedIn dela.
