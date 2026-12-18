# QA-Mobile-Specialist

Skill para o Claude Code que atua como **QA Sênior especialista em mobile**: explora o app no emulador ou dispositivo, planeja cenários, automatiza com [Maestro](https://docs.maestro.dev/), executa e entrega um relatório com evidências.

## Arquitetura

Uma **skill principal com referências separadas** + o **servidor MCP do Maestro** para controlar o app. Não há subagentes: o trabalho é sequencial (explorar → planejar → automatizar → executar), e separar as etapas em agentes perderia o contexto que uma etapa passa para a outra.

```text
.claude/skills/qa-mobile/
├── SKILL.md                         # perfil, ferramentas, fluxo em 7 etapas, regras (sempre carregado)
└── references/                      # carregadas sob demanda, na etapa em que são usadas
    ├── exploration.md               # Exploração: como navegar e mapear telas e IDs
    ├── test-design.md               # Conhecimento: técnicas, prioridade, formato de cenário
    ├── maestro.md                   # Automação: estrutura da suíte, seletores, esperas, antipadrões
    └── execution-reporting.md       # Validação: execução, classificação de falhas, relatório
.mcp.json                            # registra `maestro mcp` (controle do app pelo agente)
```

| Camada | O que fornece |
|---|---|
| Skill (`SKILL.md` + references) | Conhecimento e método do QA Sênior |
| MCP do Maestro | `list_devices`, `inspect_screen`, `run` (comandos YAML), `take_screenshot`, `cheat_sheet` |
| Terminal | `maestro test` / `check-syntax` com relatórios, `adb` (logcat, instalação) |
| Arquivos | Criação da suíte `mobile-tests/` e da documentação no projeto do app |

## Pré-requisitos
- Maestro CLI (exemplos validados com `check-syntax` na 2.13.0) e Java.
- Android: emulador ou dispositivo com depuração USB. Para usar `adb` direto, coloque `%LOCALAPPDATA%\Android\Sdk\platform-tools` no PATH (a skill procura nesse local se não estiver).
- iOS: macOS com Xcode e simulador.

## Uso
1. Abra o Claude Code nesta pasta (ou copie `.claude/skills/qa-mobile` para `~/.claude/skills/` para ter a skill em qualquer projeto, e o `.mcp.json` para o projeto do app). Aprove o servidor MCP `maestro` quando solicitado.
2. Ligue o emulador com o app instalado.
3. Peça, por exemplo:
   > Analise o aplicativo `com.empresa.app` disponível no emulador. Explore a tela de login, identifique os campos, botões, validações e possíveis cenários. Depois, desenvolva e execute os testes automatizados utilizando Maestro.

A skill também pode ser chamada explicitamente com `/qa-mobile`.

> `.mcp.json` usa `cmd /c maestro mcp` (Windows). Em macOS/Linux, troque por `"command": "maestro", "args": ["mcp"]`.

## Garantias de comportamento
Comandos Maestro apenas da versão instalada (via `cheat_sheet`); nenhuma asserção enfraquecida para passar; falhas classificadas (app / script / ambiente / instabilidade / configuração); nada enviado à nuvem (Maestro Cloud, comandos de IA), nenhuma transação real e nenhum dado alterado sem autorização.
