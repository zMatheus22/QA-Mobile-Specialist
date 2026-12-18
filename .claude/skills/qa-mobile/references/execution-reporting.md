# Execução, análise de falhas e relatório

## Executar
Antes: `maestro check-syntax <pasta-da-suíte>`. Depois execute pelo terminal, que produz relatório e artefatos persistentes (`<ts>` = data-hora, por exemplo `2026-12-18_1530`):

```bash
maestro test mobile-tests/ \
  --format junit --output mobile-tests/reports/<ts>/report.xml \
  --test-output-dir mobile-tests/reports/<ts>/artifacts \
  -e TEST_USER_EMAIL=... -e TEST_USER_PASSWORD=...
```
- Um teste: passe o arquivo no lugar da pasta. Subconjunto: `--include-tags=smoke`.
- Vários dispositivos: `--udid <id>`. `--format html` gera um relatório para humanos.
- `artifacts/` contém `commands.json` (cada comando com status e erro), `logs/` e as `takeScreenshot` da execução. No Android, junte o `adb logcat -d -t 500 > mobile-tests/reports/<ts>/logcat.txt` logo após uma falha.
- O `run` do MCP (com `files`/`dir`) serve para iterar rápido na depuração. A execução que vale para o relatório é a do terminal com artefatos.

## Analisar cada falha
1. Leia o erro e o comando que falhou em `commands.json` ou na saída.
2. Veja a última screenshot. Se o dispositivo ainda estiver na tela da falha, use `inspect_screen`.
3. Reproduza manualmente o passo (`run` com YAML inline) para separar app de script.
4. Classifique:

| Classe | Sinais típicos | Ação |
|---|---|---|
| **App (bug real)** | Reproduz manualmente; comportamento diverge do esperado/regra; crash no logcat | **Não mexa na asserção.** Registre como bug com passos, esperado × obtido e evidências |
| **Script** | Seletor errado/desatualizado, texto parcial em `text:`, passo faltando, caminho de `runFlow` errado | Corrija a causa (não a sintoma) e reexecute |
| **Ambiente** | Dispositivo offline, app não instalado, driver do Maestro, rede do backend fora | Corrija o ambiente ou registre bloqueio; teste fica **não executado** |
| **Instabilidade (flaky)** | Passa e falha sem mudança; timing/animação/rede | Reexecute até 2× para confirmar. Investigue a causa (espera adequada, estado inicial). Reporte como instável, **nunca** como aprovado limpo |
| **Configuração** | Variável `-e` ausente, `appId` errado, `config.yaml` filtrando o teste | Corrija a configuração e documente |

5. Depois de corrigir o script, reexecute o teste **e** os vizinhos que compartilham o subflow alterado.

Nunca: afrouxar, remover ou trocar uma asserção para passar; adicionar `optional: true` ou `retry` para silenciar falha; marcar como aprovado algo que só passou na repetição sem explicar.

## Documentação por funcionalidade (`docs/<funcionalidade>.md`)
Seções, nesta ordem:
1. **Escopo**: o que é testado e o que fica de fora.
2. **Mapa da funcionalidade**: telas, elementos e seletores (da exploração).
3. **Cenários**: no formato de `test-design.md`, com o link para o arquivo YAML.
4. **Pré-condições e dados**: variáveis necessárias, usuários de teste.
5. **Como executar**: o comando exato.
6. **Última execução**: data, dispositivo/OS, versão do app, versão do Maestro, resultado por cenário e link para `reports/<ts>/`.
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
Apresente ao usuário (e salve um resumo em `docs/<funcionalidade>.md` › Última execução). Os números devem vir da execução real, não de estimativa.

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
- Melhorias recomendadas (testabilidade, IDs ausentes, regras a confirmar): ...
```
