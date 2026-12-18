# Automação com Maestro

Fonte da verdade: o `cheat_sheet` do MCP (gerado a partir do parser da versão **instalada**) e https://docs.maestro.dev/. Se um comando ou chave não aparecer lá, não use. Validação: `maestro check-syntax <arquivo-ou-pasta>`. O `run` do MCP também valida a sintaxe.

## Estrutura do projeto
Use a estrutura existente se houver. Senão, crie esta (a pasta pode ter outro nome se o projeto já tiver convenção):

```text
mobile-tests/
├── config.yaml              # config do workspace Maestro (precisa ficar na raiz da pasta passada ao `maestro test`)
├── tests/                   # 1 arquivo = 1 cenário (ou grupo pequeno e coeso)
│   └── login/
│       ├── login-001-sucesso.yaml
│       └── login-002-senha-invalida.yaml
├── flows/                   # subflows reutilizáveis; NUNCA executados sozinhos
│   ├── common/launch-clean.yaml
│   └── login/fazer-login.yaml
├── data/
│   └── test-data.js         # massa de dados não sensível (carregada via runScript)
├── docs/
│   └── login.md             # mapa, cenários, IDs, última execução
├── reports/                 # saída das execuções (no .gitignore)
└── README.md                # como executar, índice de funcionalidades, último resultado
```

Por que é diferente da referência `config/config.yaml`: o Maestro procura `config.yaml` na raiz do workspace. Com ele em subpasta, cada execução precisaria de `--config`. Massa em `.js` em vez de `.yaml`: o Maestro não carrega YAML arbitrário como variáveis, mas executa JS via `runScript`.

### config.yaml (workspace)
```yaml
flows:
  - "tests/**"        # só os testes; subflows em flows/ ficam de fora
includeTags: []       # opcional
excludeTags:
  - wip
```
Execute sempre passando a **raiz** da suíte (`maestro test mobile-tests/`). Com `maestro test mobile-tests/tests/`, o Maestro não lê o `config.yaml` e não encontra flows em subpastas ("Top-level directories do not contain any Flows").

## Anatomia de um teste
```yaml
appId: com.exemplo.app   # literal; use ${APP_ID} só se a mesma suíte rodar contra vários appIds
name: "LOGIN-002 — Login com senha inválida exibe erro"
tags:
  - login
  - regression
  - p1
---
- runFlow: ../../flows/common/launch-clean.yaml   # caminhos de runFlow são relativos ao arquivo atual
- tapOn:
    id: "et_email"
- inputText: ${TEST_USER_EMAIL}
- tapOn:
    id: "et_senha"
- inputText: "SenhaErrada!1"
- hideKeyboard
- tapOn:
    id: "btn_entrar"
# Asserções do resultado esperado — é aqui que o teste prova algo
- extendedWaitUntil:
    visible:
      id: "tv_erro_login"
    timeout: 10000
- assertVisible:
    id: "tv_erro_login"
    text: "E-mail ou senha incorretos"
- assertNotVisible:
    id: "home_container"
- takeScreenshot: LOGIN-002-final   # vai para o --test-output-dir da execução
```

Subflow reutilizável (`flows/common/launch-clean.yaml`):
```yaml
appId: com.exemplo.app   # literal; use ${APP_ID} só se a mesma suíte rodar contra vários appIds
---
- launchApp:
    clearState: true
- extendedWaitUntil:
    visible:
      id: "et_email"
    timeout: 15000
```

## Seletores (ordem de preferência)
1. `id:` (resource-id/testID/accessibilityIdentifier estável).
2. `text:` estável e não dinâmico. Lembre que é regex de string inteira e sem diferenciar maiúsculas: escape `.`, `(`, `?`, `+` e use `.*` para partes dinâmicas.
3. Combinações e relativos: `id` + `text`, `below`/`above`/`leftOf`/`rightOf`, `childOf`, `containsChild`, `containsDescendants`, filtros `enabled`/`checked`/`selected`/`focused`.
4. `index:`, só quando a ordem é garantida (e comente o motivo).
5. `point:` ou coordenadas: último recurso, com justificativa e recomendação de testabilidade registrada.

Textos que mudam com o idioma ou com a cópia de marketing são frágeis: prefira `id`. Se só existir texto, centralize-o em variável (`env` ou `data/test-data.js`).

## Esperas
- O Maestro já espera o elemento aparecer nos comandos com seletor. **Não** existe "sleep" e você não deve simulá-lo.
- Use `extendedWaitUntil` (`visible`/`notVisible` + `timeout`) para operações lentas e conhecidas (login, rede).
- `waitForAnimationToEnd` após transições animadas que atrapalhem a leitura da tela.

## Asserções
- Todo teste termina validando o **resultado** (tela de destino, mensagem, estado do elemento, valor persistido), não apenas que os passos rodaram.
- Valide também o que **não** deve acontecer quando isso for relevante (`assertNotVisible`).
- Estado: `assertVisible` com `enabled: false`, `checked: true` etc.
- Valores: `copyTextFrom` + `assertTrue: ${maestro.copiedText == '...'}`.
- `assertWithAI`, `assertNoDefectsWithAI` e `extractTextWithAI` enviam screenshots para um LLM externo e são `optional` por padrão: **não use sem autorização**. Mesmo autorizados, eles não substituem asserções determinísticas.

## Dados e segredos
- Variáveis: `env:` no cabeçalho do flow, `-e CHAVE=valor` na CLI ou variáveis de shell com prefixo `MAESTRO_` (lidas automaticamente pelo Maestro). Credenciais **sempre** por variável, nunca escritas no YAML versionado.
- Massa não sensível em `data/test-data.js`:
  ```js
  output.login = { senhaInvalida: 'SenhaErrada!1', emailMalformado: 'usuario@' }
  ```
  Uso: `- runScript: ../../data/test-data.js` e depois `- inputText: ${output.login.senhaInvalida}`.
- Dados únicos por execução: `inputRandomEmail`, `inputRandomText`, `evalScript: ${output.ts = Date.now()}`.

## Independência e estado
- Cada teste começa de um estado conhecido (`launchApp` com `clearState: true` via subflow), salvo quando o objetivo do teste for justamente a persistência.
- Pré-condições de navegação (por exemplo, estar logado) via subflow, não via ordem de execução.
- Ao alterar o estado do dispositivo (modo avião, orientação, modo escuro), restaure-o no `onFlowComplete` do teste.
- `runFlow` com `when` serve para lidar com estados legítimos e variáveis do app (onboarding na primeira execução, popup de permissão). **Não** use para pular um passo que deveria acontecer.

## Antipadrões (não faça)
- `optional: true` em passos que validam comportamento.
- `retry` envolvendo o teste inteiro ou escondendo instabilidade do app (no máximo um bloco pequeno e justificado, com comentário).
- Coordenadas fixas como seletor principal.
- Um YAML gigante com todos os cenários, ou um arquivo por comando.
- Testes que dependem do resultado de outro teste.
- Asserção genérica que sempre passa (por exemplo, verificar um elemento que existe em todas as telas).

## Nomenclatura
- Arquivo: `<func>-<NNN>-<slug>.yaml` (minúsculas, hífen), espelhando o ID do cenário.
- `name:` no flow: `"<ID> — <nome do cenário>"`.
- Tags: funcionalidade (`login`), suíte (`smoke`/`regression`), prioridade (`p1`..`p4`), `wip` para o que ainda não está estável. Plataforma (`android`/`ios`) só se o teste for específico de uma.

## Multiplataforma
Mantenha um teste por cenário. Diferenças pontuais de plataforma com `runFlow` + `when: { platform: iOS }`. Se os seletores divergirem muito, crie subflows específicos por plataforma em `flows/`.
