# vistoria-harness

Peças do harness comuns a todos os projetos do sistema de vistorias —
projeto de exemplo do livro *Desenvolvimento Acelerado com IA*, Capítulo 23.

| Arquivo | O que é |
|---|---|
| `CONSTITUTION.md` | Regras inquebráveis do sistema, com código estável e escopo |
| `RULES.md` | Projeção operacional da Constitution, carregada em toda sessão |
| `hooks/verificar.mjs` | Hook Stop: roda `npm run check` do projeto e devolve a falha ao agente (exit 2) |

## Como usar (por enquanto)

Clone este repositório ao lado dos projetos:

```
Projetos/
  vistoria-harness/
  vistoria-web/
  vistoria-app/
```

No `CLAUDE.md` do projeto:

```
@../vistoria-harness/RULES.md
```

No `.claude/settings.json` do projeto:

```json
{ "hooks": { "Stop": [ { "hooks": [ { "type": "command",
  "command": "node \"$CLAUDE_PROJECT_DIR/../vistoria-harness/hooks/verificar.mjs\"" } ] } ] } }
```

## Limites conhecidos deste arranjo

- A primeira importação de fora do projeto pede aprovação no Claude Code. Sem
  ela — por exemplo, em `claude -p` numa máquina nova — as regras da casa não
  carregam, e nada avisa.
- Sem a pasta vizinha, a importação some em silêncio e o hook sai com exit 1
  (`Cannot find module`), que não bloqueia nada.
- `AGENTS.md` não tem importação: OpenCode, Codex e ZCode só recebem um
  ponteiro em texto.

O Capítulo 24 resolve isso empacotando este repositório como plugin.
