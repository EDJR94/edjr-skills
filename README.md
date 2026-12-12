# edjr-skills

Skills do Edilson Santos Jr. Cada pasta é uma skill: um arquivo `SKILL.md` que o agente segue.

| Skill | O que faz |
| --- | --- |
| [kit-vagas](kit-vagas/) | Revisa o perfil do LinkedIn, monta buscas de vagas com links prontos e diz se vale se candidatar a uma vaga, sem inventar nada e sem mexer na sua conta. |

## Instalar uma skill

Claude (site ou app, inclusive no plano grátis): baixe o zip da skill, como o [kit-vagas.zip](kit-vagas.zip). Ligue a execução de código nas [configurações](https://claude.ai/settings/capabilities) e envie o zip na página de [skills](https://claude.ai/customize/skills/yours).

ChatGPT, Gemini ou outro chat: copie o texto do `SKILL.md` e cole como primeira mensagem.

Claude Code:

```bash
git clone https://github.com/EDJR94/edjr-skills.git
mkdir -p ~/.claude/skills
cp -R edjr-skills/kit-vagas ~/.claude/skills/
```

Cursor, na pasta de skills pessoais:

```bash
git clone https://github.com/EDJR94/edjr-skills.git
mkdir -p ~/.cursor/skills
cp -R edjr-skills/kit-vagas ~/.cursor/skills/
```

Abra um chat novo e peça em português, por exemplo: "Quero melhorar meu LinkedIn para vagas de analista de dados".

## Gerar o zip

Depois de mudar uma skill, gere o zip de novo na raiz do repositório:

```bash
zip -r kit-vagas.zip kit-vagas -x '*.DS_Store'
```
