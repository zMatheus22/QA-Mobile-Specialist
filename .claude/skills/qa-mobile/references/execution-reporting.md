# Execução, análise de falhas e relatório

## Executar
Se o projeto tem um script de execução (npm, make, PowerShell, pipeline), use-o: ele pode montar a lista de flows, passar variáveis, mascarar segredos e gerar relatórios. Sem script, execute pelo terminal, que produz relatório e artefatos persistentes. Antes: `maestro check-syntax` com os arquivos da suíte (ele não aceita pasta; veja `maestro.md`).

```bash
mkdir -p mobile-tests/reports/<ts>          # o Maestro NÃO cria a pasta do --output: sem ela, o relatório não é gerado (e não há aviso)
maestro test mobile-tests/ \
  --format junit --output mobile-tests/reports/<ts>/report.xml \
  --debug-output mobile-tests/reports/<ts>/artifacts --flatten-debug-output \
  -e TEST_USER_EMAIL="$TEST_USER_EMAIL" -e TEST_USER_PASSWORD="$TEST_USER_PASSWORD"
```
(`<ts>` = data-hora, por exemplo `2026-12-18_1530`.) O exemplo usa `--debug-output` em vez de `--test-output-dir` porque só ele mantém todos os artefatos, inclusive o `maestro.log` com os valores de `-e`, dentro da pasta escolhida (veja a tabela abaixo).

- **Individual:** passe o arquivo no lugar da pasta (`maestro test tests/login/login-002-credenciais-invalidas.yaml`). **Vários arquivos:** liste-os. **Por tag:** `--include-tags=smoke` / `--exclude-tags=wip`.
- **Formatos:** `--format junit` (XML para CI), `html` (resumo com screenshots das falhas) ou `html-detailed` (com os passos e os `label`). O relatório vai para `--output`, fora da pasta de artefatos.
- **Dispositivos:** `--udid <id>` (aceita lista separada por vírgula). Com vários dispositivos conectados, `--shard-split N` divide os flows entre N dispositivos e `--shard-all N` roda todos os flows em cada um.
- **Código de saída:** diferente de zero quando algum flow falha (use para falhar o job).
- Não use `--analyze`: ele envia logs e screenshots ao Maestro Cloud.
- O `run` do MCP (com `files`/`dir`) serve para iterar rápido na depuração. A execução que vale para o relatório é a do terminal com artefatos. Pelo MCP não há pasta de artefatos: um `takeScreenshot` grava o PNG no diretório de trabalho do servidor (apague-o depois).

### Onde ficam os artefatos (verificado no Maestro 2.13)
| Opção | Local | Grava também em `~/.maestro/tests/`? |
|---|---|---|
| nenhuma | `~/.maestro/tests/<data-hora>/` (Windows: `%USERPROFILE%\.maestro\tests\`) | é o próprio local |
| `--test-output-dir X` (ou `testOutputDir` no `config.yaml`) | `X/<data-hora>/<nome do flow>/` | **sim**: o `maestro.log` da sessão, com os valores de `-e` |
| `--debug-output Y` | `Y/.maestro/tests/<data-hora>/` (inclui o `maestro.log` da sessão e as pastas dos flows) | não |
| `--debug-output Z --flatten-debug-output` | `Z/<nome do flow>/` e `Z/maestro.log`, sem data-hora: caminho fixo, bom para CI | não |
| `run` do MCP | sem pasta de artefatos | não (mas a resposta devolve os valores de `env`) |

Dentro da pasta de cada flow (o nome da pasta é o `name:` do flow):
```text
<nome do flow>/
├── commands.json          # cada comando com status, erro e label
├── manifest.json
├── logs/maestro.log       # log do flow
├── logs/device-logcat.txt # Android: logcat do dispositivo durante o flow (iOS: logs do simulador)
├── screenshots/           # screenshot automático do comando que falhou
├── screen-hierarchy/      # hierarquia da tela (JSON) no comando que falhou: texto exato de cada elemento
└── takeScreenshot/        # screenshots pedidos no flow
```
A versão instalada pode mudar esse layout: confira na primeira execução antes de automatizar caminhos.

## Analisar cada falha
1. Leia o erro e o comando que falhou em `commands.json` ou na saída.
2. Veja o screenshot e a `screen-hierarchy/` do passo que falhou. A hierarquia mostra o texto exato (inclusive caracteres invisíveis, como o espaço não separável U+00A0 em valores de moeda). Se o dispositivo ainda estiver na tela da falha, use `inspect_screen`.
3. Use o `device-logcat.txt` (Android) para erros de rede, HTTP e crash.
4. Reproduza manualmente o passo (`run` com YAML inline) para separar app de script.
5. Classifique:

| Classe | Sinais típicos | Ação |
|---|---|---|
| **App (bug real)** | Reproduz manualmente; comportamento diverge do esperado/regra; crash no logcat | **Não mexa na asserção.** Registre como bug com passos, esperado × obtido e evidências |
| **Script** | Seletor errado/desatualizado, texto parcial ou com caractere diferente em `text:`, passo faltando, caminho de `runFlow` errado, asserção que depende de horário/idioma | Corrija a causa (não o sintoma) e reexecute |
| **Ambiente** | Dispositivo offline, app não instalado, driver do Maestro (`driver did not start up in time`), backend fora | Corrija o ambiente ou registre bloqueio; teste fica **não executado**. Driver lento em emulador recém-iniciado: `MAESTRO_DRIVER_STARTUP_TIMEOUT=180000` (ms; padrão 15000 no Android, 120000 no iOS). Se a falha ocorre antes dos flows, não há relatório JUnit |
| **Instabilidade (flaky)** | Passa e falha sem mudança; timing/animação/rede | Reexecute até 2× para confirmar. Investigue a causa (espera adequada, estado inicial). Reporte como instável, **nunca** como aprovado limpo |
| **Configuração** | Variável `-e` ausente, `appId` errado, `config.yaml` filtrando o teste, `name:` com caractere proibido (`InvalidPathException` no Windows) | Corrija a configuração e documente |

6. Depois de corrigir o script, reexecute o teste **e** os vizinhos que compartilham o subflow alterado.
7. **Teste novo ou corrigido** só conta como estável depois de **2 execuções aprovadas seguidas**, cada uma partindo do estado inicial do próprio teste. Uma aprovação isolada pode ser sorte de timing.

Nunca: afrouxar, remover ou trocar uma asserção para passar; adicionar `optional: true` ou `retry` para silenciar falha; marcar como aprovado algo que só passou na repetição sem explicar.

## Evidências são sensíveis
- `commands.json`, `maestro.log`, `screen-hierarchy/*.json` e o logcat podem conter credenciais e dados pessoais exibidos na tela. Todo valor passado com `-e` ou por variável de shell `MAESTRO_*` aparece em texto puro no `maestro.log` e no `commands.json`, mesmo que o flow não o use (o prefixo `MAESTRO_` não protege nada). **Screenshots** não podem ser mascarados por substituição de texto.
- Sem opção de saída, ou com `--test-output-dir`, os logs se acumulam em `~/.maestro/tests/`. Em exploração manual, aponte `--debug-output` para uma pasta temporária e apague-a depois. Se já houve execuções com credenciais reais sem `--debug-output`, avise o usuário que `~/.maestro/tests/` pode conter esses valores.
- Mascarar só o valor exato das variáveis não basta: o app pode exibir o valor formatado (documento com máscara `000.000.000-00`, telefone `(00) 00000-0000`). Mascare também as variantes formatadas.
- Não versione evidências (`.gitignore`), restrinja o acesso aos artefatos da pipeline e não cole valores sensíveis no relatório.

## Relatório de falha em Markdown
Se o projeto gera relatórios automaticamente, use o gerador dele e complete só o que ele não faz (em geral, a classificação). Senão, escreva um `.md` por flow que falhou, com:

1. Identificação: ID e título do cenário, arquivo do flow, ambiente, dispositivo/OS, versão do app e do Maestro, data.
2. Objetivo, pré-condições, dados (só nomes de variáveis, nunca valores sensíveis).
3. **Passo a passo com situação de cada etapa** (executada / falhou aqui / não executada), casando as etapas documentadas com o `commands.json` pelo `label` ou pelo marcador de etapa (veja `maestro.md` › Etapas rastreáveis).
4. Resultado esperado × observado e a mensagem de erro.
5. Evidências com links relativos: screenshot, `screen-hierarchy`, `maestro.log`, `device-logcat.txt`, `commands.json`. Em links Markdown, troque espaços do caminho por `%20` (as pastas dos flows têm o `name:`, com espaços).
6. Classificação da falha (app/script/ambiente/instabilidade/configuração) e, se for do app, o bug report abaixo.

## Documentação por funcionalidade
Use o formato do projeto (YAML, Markdown, ferramenta externa). Sem formato definido, use `docs/<funcionalidade>.md` com estas seções, nesta ordem:
1. **Escopo**: o que é testado e o que fica de fora.
2. **Mapa da funcionalidade**: telas, elementos e seletores (da exploração).
3. **Cenários**: no formato de `test-design.md`, com o link para o arquivo YAML.
4. **Pré-condições e dados**: variáveis necessárias, usuários de teste.
5. **Como executar**: o comando exato.
6. **Última execução**: data, dispositivo/OS, versão do app, versão do Maestro, resultado por cenário e link para os relatórios.
7. **Bugs e riscos abertos**.

O `README.md` da suíte mantém: pré-requisitos, como executar tudo e por tag, as variáveis exigidas e o índice de funcionalidades com o status da última execução.

## Bug report (para cada falha classificada como App)
```markdown
**[BUG] <título objetivo>** — Severidade: Crítica/Alta/Média/Baixa
- Ambiente: <dispositivo, OS, versão do app, build>
- Cenário: <ID> · Arquivo: <yaml>
- Passos para reproduzir: 1... 2... 3...
- Esperado: ...
- Obtido: ...
- Evidências: <screenshot>, <trecho do logcat>, <commands.json>
- Frequência: sempre / intermitente (x de y)
```

## Relatório final
Apresente ao usuário (e salve um resumo na documentação da funcionalidade › Última execução). Os números devem vir da execução real, não de estimativa.

```markdown
# Relatório de QA — <funcionalidade> — <data>

## Resumo da atividade
- Funcionalidade analisada: ...
- Telas exploradas: ...
- Cenários identificados: N (P1: a · P2: b · P3: c · P4: d)
- Testes automatizados: M (lista de IDs) · Manuais: K (motivo)

## Resultados (dispositivo, OS, versão do app, Maestro x.y.z)
| Executados | Aprovados | Reprovados | Instáveis | Não executados |
|---|---|---|---|---|
| | | | | |

| ID | Cenário | Resultado | Observação |
|---|---|---|---|

## Problemas identificados
| # | Descrição | Etapa/passo | Classificação | Evidência |
|---|---|---|---|---|

## Arquivos criados ou modificados
- `caminho` — o que mudou

## Próximos passos
- Cenários ainda não automatizados: ...
- Riscos identificados: ...
- Melhorias recomendadas (testabilidade, acessibilidade, IDs ausentes, regras a confirmar): ...
```
