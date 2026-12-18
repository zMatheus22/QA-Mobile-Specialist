# QA-Mobile-Specialist

Skill para o Claude Code que atua como **QA Sênior especialista em mobile**: explora o app no emulador ou dispositivo, planeja cenários, automatiza com [Maestro](https://docs.maestro.dev/), executa, classifica falhas e entrega relatórios com evidências. É **genérica**: funciona em qualquer projeto e se adapta às convenções de cada um por meio de um arquivo de instruções locais (`QA-MOBILE.md`).

## Arquitetura

Uma **skill principal com referências separadas** + o **servidor MCP do Maestro** para controlar o app. Não há subagentes: o trabalho é sequencial (explorar → planejar → automatizar → executar), e separar as etapas em agentes perderia o contexto que uma etapa passa para a outra.

```text
.claude/skills/qa-mobile/
├── SKILL.md                         # perfil, ferramentas, fluxo em 7 etapas, regras (sempre carregado)
└── references/                      # carregadas sob demanda, na etapa em que são usadas
    ├── exploration.md               # Exploração: navegar, mapear telas e IDs, armadilhas de observação
    ├── test-design.md               # Planejamento: técnicas, cobertura, prioridade, dados, formato de cenário
    ├── maestro.md                   # Automação: estrutura, config.yaml, seletores, esperas, subflows, manutenção
    ├── execution-reporting.md       # Execução: artefatos, classificação de falhas, relatórios Markdown
    ├── ci-cd.md                     # Pipeline: emulador, variáveis, relatórios, estratégia de suítes
    └── project-instructions.md      # Modelo do QA-MOBILE.md (instruções locais de cada projeto)
.mcp.json                            # registra `maestro mcp` (controle do app pelo agente)
```

| Camada | O que fornece |
|---|---|
| Skill (`SKILL.md` + references) | Conhecimento e método do QA Sênior, genérico |
| `QA-MOBILE.md` no projeto do app | Convenções locais (pastas, IDs, documentação, scripts, pipeline); prevalece sobre os exemplos da skill |
| MCP do Maestro | `list_devices`, `inspect_screen`, `run` (comandos YAML), `take_screenshot`, `cheat_sheet` |
| Terminal | `maestro test` / `check-syntax` com relatórios, `adb` (logcat, instalação) |

## Pré-requisitos
- Maestro CLI e Java. Conteúdo revisado e exemplos validados com o Maestro **2.13.0** (Android).
- Android: emulador ou dispositivo com depuração USB. Para usar `adb` direto, coloque `platform-tools` do Android SDK no PATH (a skill procura em `%LOCALAPPDATA%\Android\Sdk\platform-tools` e `$ANDROID_HOME/platform-tools`).
- iOS: macOS com Xcode e simulador.

## Instalação
1. Copie `.claude/skills/qa-mobile` para `~/.claude/skills/` (todos os projetos) ou para `.claude/skills/` do projeto do app.
2. Registre o MCP do Maestro, de uma destas formas:
   - `claude mcp add maestro -- maestro mcp` (no Windows: `claude mcp add maestro -- cmd /c maestro mcp`);
   - ou copie o `.mcp.json` para a raiz do projeto do app. O arquivo deste repositório usa `cmd /c maestro mcp` (Windows); em macOS/Linux use `"command": "maestro", "args": ["mcp"]`.
   Um `.mcp.json` só é carregado numa **sessão nova** do Claude Code e precisa ser aprovado. Sem o MCP, a skill usa o terminal (funciona, mas é mais lento).
3. Opcional, recomendado: crie um `QA-MOBILE.md` no projeto do app a partir do modelo em [`references/project-instructions.md`](.claude/skills/qa-mobile/references/project-instructions.md). A própria skill propõe criá-lo quando encontra convenções não documentadas.

## Uso
1. Ligue o emulador com o app instalado.
2. Peça, por exemplo:
   > Analise o aplicativo `com.empresa.app` disponível no emulador. Explore a tela de login, identifique os campos, botões, validações e possíveis cenários. Depois, desenvolva e execute os testes automatizados utilizando Maestro.

A skill também pode ser chamada explicitamente com `/qa-mobile`.

## Evolução
Melhorias descobertas usando a skill em um projeto seguem esta separação:
- **Genérico** (comportamento do Maestro, boa prática de automação, armadilha comum de apps) → este repositório.
- **Específico** (pastas, IDs, regras de negócio, pipeline de um projeto) → `QA-MOBILE.md` daquele projeto.

## Garantias de comportamento
Analisa a estrutura existente antes de propor mudanças; comandos Maestro apenas da versão instalada (via `cheat_sheet`/documentação); nenhuma asserção enfraquecida para passar; falhas classificadas (app / script / ambiente / instabilidade / configuração); nada enviado à nuvem (Maestro Cloud, `--analyze`, comandos de IA) sem autorização; nenhuma transação real nem dado alterado sem autorização; credenciais fictícias em cenários negativos; dados pessoais e segredos tratados como sensíveis nas evidências.
