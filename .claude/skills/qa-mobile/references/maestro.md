# Automação com Maestro

Fonte da verdade: o `cheat_sheet` do MCP (gerado a partir do parser da versão **instalada**) e https://docs.maestro.dev/. Se um comando ou chave não aparecer lá, não use.

Validação: `maestro check-syntax <arquivo> [<arquivo>...]`. Ele **não aceita pasta** ("is a directory"), confere se os caminhos de `runFlow` existem, mas não valida o JavaScript dentro de `${}` nem o `config.yaml` (que não é um flow). Para checar tudo:
- bash: `maestro check-syntax $(find tests flows -name "*.yaml")`
- PowerShell: `maestro check-syntax (Get-ChildItem tests,flows -Recurse -Filter *.yaml).FullName`

O `run` do MCP também valida a sintaxe. Para escrever um flow iterativamente, `maestro test -c <arquivo>` (modo contínuo) reexecuta a cada alteração salva.

## Estrutura do projeto
**Primeiro descubra e adote a estrutura existente** (veja SKILL.md › Etapa 1 e o `QA-MOBILE.md` do projeto, se houver). Nomes de pasta, formato de documentação e scripts variam de projeto para projeto. Só sem estrutura prévia, crie esta (a pasta pode ter outro nome se o projeto já tiver convenção):

```text
mobile-tests/
├── config.yaml              # config do workspace Maestro (raiz da pasta passada ao `maestro test`, ou em .maestro/)
├── tests/                   # 1 arquivo = 1 cenário (ou grupo pequeno e coeso)
│   └── login/
│       ├── login-001-sucesso.yaml
│       └── login-002-credenciais-invalidas.yaml
├── flows/                   # subflows reutilizáveis; NUNCA executados sozinhos
│   ├── common/launch-clean.yaml
│   └── login/fazer-login.yaml
├── data/
│   └── test-data.js         # massa de dados não sensível (carregada via runScript)
├── docs/
│   └── login.md             # mapa, cenários, IDs, última execução
├── reports/                 # saída das execuções (no .gitignore)
├── QA-MOBILE.md             # instruções locais para a skill (modelo em project-instructions.md)
└── README.md                # como executar, índice de funcionalidades, último resultado
```

Massa em `.js` em vez de `.yaml`: o Maestro não carrega YAML arbitrário como variáveis, mas executa JS via `runScript`.

### config.yaml (workspace)
Chaves documentadas: `flows`, `includeTags`, `excludeTags`, `executionOrder`, `testOutputDir` e `platform`. O arquivo fica na raiz da pasta passada ao `maestro test` (ou em `.maestro/`); outro local exige `--config <arquivo>`.

```yaml
flows:
  - "tests/**"        # recursivo; subflows em flows/ ficam de fora
  - "!tests/**/rascunho-*"   # "!" exclui o que um padrão positivo incluiu
includeTags: []       # opcional
excludeTags:
  - wip
testOutputDir: reports/artifacts   # opcional; --test-output-dir na CLI tem precedência. Ainda grava o maestro.log da sessão (com os valores de -e) em ~/.maestro/tests/: com credenciais, prefira --debug-output na CLI
```

- **Descoberta:** sem `flows:`, o Maestro só executa os arquivos do **primeiro nível** da pasta passada e ignora subpastas. Com `maestro test mobile-tests/tests/` (subpasta), o `config.yaml` da raiz não é lido e flows em subpastas não são encontrados ("Top-level directories do not contain any Flows"). Execute passando a raiz da suíte, ou liste os arquivos.
- **Ordem:** a ordem de execução não é garantida. Se for indispensável, use `executionOrder` (`flowsOrder` com nomes de arquivo sem `.yaml` ou o `name:` do flow; `continueOnFailure: false` cancela o resto ao falhar). Prefira testes independentes.
- **Tags na CLI** têm precedência sobre o `config.yaml`. Dentro de um mesmo parâmetro, a lista é OU (`--include-tags=smoke,login`); entre `--include-tags` e `--exclude-tags` vale E.

## Anatomia de um teste
```yaml
appId: com.exemplo.app   # literal; use ${APP_ID} se a mesma suíte rodar contra vários appIds/ambientes
name: "LOGIN-002 — Login com credenciais inválidas exibe erro"
tags:
  - login
  - regression
  - p1
---
- runFlow: ../../flows/common/launch-clean.yaml   # caminhos de runFlow são relativos ao arquivo atual
- runScript: ../../data/test-data.js              # massa não sensível (usuário fictício)
- tapOn:
    id: "et_email"
- eraseText: 50                                   # inputText acrescenta: limpe se o campo puder vir preenchido
- inputText: ${output.login.emailInexistente}
- tapOn:
    id: "et_senha"
- inputText: ${output.login.senhaInvalida}
- hideKeyboard
- tapOn:
    id: "btn_entrar"
    label: "Enviar login com credenciais inválidas"   # texto legível no console e nos relatórios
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
- takeScreenshot: LOGIN-002-final   # vai para takeScreenshot/ nos artefatos do flow
```

Subflow reutilizável (`flows/common/launch-clean.yaml`):
```yaml
appId: com.exemplo.app
---
- launchApp:
    clearState: true
- extendedWaitUntil:
    visible:
      id: "et_email"
    timeout: 15000
```

Subflow **parametrizado** (um passo repetido com dados diferentes, como abrir várias telas a partir de um menu):
```yaml
# flows/common/abrir-tela-e-voltar.yaml — parâmetros: ALVO, TELA, TITULO
appId: com.exemplo.app
---
- tapOn:
    id: ${ALVO}
- extendedWaitUntil:
    visible:
      id: "${TELA}-botao-voltar"
    timeout: 15000
- assertVisible: ${TITULO}
- back
- assertNotVisible:
    id: "${TELA}-botao-voltar"
```
Chamada no teste:
```yaml
- runFlow:
    file: ../../flows/common/abrir-tela-e-voltar.yaml
    env: { ALVO: "home-botao-pedidos", TELA: "pedidos", TITULO: "Meus pedidos" }
```

## Etapas rastreáveis (passo documentado ↔ execução ↔ evidência)
Para o relatório dizer **em qual etapa documentada** o teste parou:
- `label:` em qualquer comando troca a descrição técnica por um texto legível no console e nos relatórios. Use nos comandos que marcam o início ou a prova de uma etapa.
- Se o projeto gera relatórios a partir do `commands.json`, um marcador no início de cada etapa permite casar o passo documentado com os comandos executados, por exemplo `- evalScript: ${'STEP LOGIN-002-01'}` (aparece como `evalScriptCommand` no `commands.json`). Coloque o marcador no flow principal, antes do `runFlow`, nunca dentro do subflow (subflows são compartilhados por vários cenários).
- Mantenha os IDs das etapas iguais aos da documentação e valide a correspondência (um script simples que compara marcadores e documentação evita divergência).

## Seletores (ordem de preferência)
1. `id:` (resource-id/testID/accessibilityIdentifier estável). Se o app segue um padrão de IDs (por exemplo `<tela>-<elemento>`), siga-o e aponte desvios.
2. `text:` estável e não dinâmico. É regex de string inteira e sem diferenciar maiúsculas: escape `.`, `(`, `?`, `+`, `$` e use `.*` para partes dinâmicas.
3. Combinações e relativos: `id` + `text`, `below`/`above`/`leftOf`/`rightOf`, `childOf`, `containsChild`, `containsDescendants`, filtros `enabled`/`checked`/`selected`/`focused`.
4. `index:`, só quando a ordem é garantida (e comente o motivo).
5. `point:` ou coordenadas: último recurso, com justificativa e recomendação de testabilidade registrada.

Cuidados:
- Textos que mudam com o idioma, com o horário ("Bom dia"/"Boa tarde") ou com a cópia de marketing são frágeis: prefira `id`. Se só existir texto, centralize-o em variável (`env` ou `data/test-data.js`).
- **Teclado e rolagem:** o teclado aberto pode cobrir o botão seguinte. Use `hideKeyboard` depois de cada `inputText` quando o próximo alvo estiver na metade de baixo da tela. Se o alvo pode estar fora da tela (telas pequenas, formulários longos), use `scrollUntilVisible` antes do `tapOn`.
- **Texto ambíguo:** o mesmo rótulo pode existir em dois lugares (item do menu lateral e aba inferior, por exemplo). Use `id` ou um relativo.
- **Formatação de locale:** moeda e números formatados costumam usar espaço não separável (U+00A0) entre o símbolo e o valor (`R$ 0,00`, `1 234,00 €`). Na regex do Maestro (Java), `\s` não casa com U+00A0: use `"R\\$[ \\u00A0][0-9.]+,[0-9]{2}"`. Em caso de dúvida, veja o texto exato no `screen-hierarchy/` dos artefatos.

## Esperas
- O Maestro já espera o elemento aparecer nos comandos com seletor. **Não** existe "sleep" e você não deve simulá-lo.
- Use `extendedWaitUntil` (`visible`/`notVisible` + `timeout`) para operações lentas e conhecidas (login, rede, logout sem indicador de progresso).
- **Timeout:** o `extendedWaitUntil` termina assim que a condição é atendida, então um timeout folgado não custa tempo quando o teste passa. Dimensione pelo pior caso do ambiente (por exemplo 60 s para uma tela que depende do backend de homologação), não pela execução rápida que você viu. Timeout justo é uma causa comum de teste instável.
- **Mensagens passageiras** (toast, snackbar, banner): verifique com `extendedWaitUntil` logo após a ação que as dispara; uma asserção alguns comandos depois pode chegar tarde.
- `waitForAnimationToEnd` após transições animadas que atrapalhem a leitura da tela.

## Asserções
- Todo teste termina validando o **resultado** (tela de destino, mensagem, estado do elemento, valor persistido), não apenas que os passos rodaram.
- Valide também o que **não** deve acontecer quando isso for relevante (`assertNotVisible`).
- Estado: `assertVisible` com `enabled: false`, `checked: true`, `selected: true` etc.
- Valores: `copyTextFrom` + `assertTrue: ${maestro.copiedText == '...'}`.
- **Sobreposições** (menu lateral, modal, bottom sheet): a tela de trás continua na hierarquia. Para provar que abriu, verifique um elemento exclusivo da sobreposição; para provar que fechou, use `assertNotVisible` desse elemento. Verificar um elemento da tela de trás passa sempre.
- `assertWithAI`, `assertNoDefectsWithAI` e `extractTextWithAI` enviam screenshots para um LLM externo e são `optional` por padrão: **não use sem autorização**. Mesmo autorizados, eles não substituem asserções determinísticas. `assertScreenshot` (comparação visual local, 2.2.0+) só com imagem de referência versionada e mesmo dispositivo/resolução.

## Dados e segredos
- Variáveis: `env:` no cabeçalho do flow, `-e CHAVE=valor` na CLI ou variáveis de shell com prefixo `MAESTRO_` (lidas automaticamente pela CLI). Credenciais **sempre** por variável, nunca escritas no YAML versionado. Nem a CLI, nem o `run` do MCP, nem o Maestro Studio leem `.env`: o script de execução (ou o shell) carrega o arquivo e repassa com `-e`.
- Massa não sensível em `data/test-data.js`:
  ```js
  output.login = { emailInexistente: 'nao.existe@exemplo.com', senhaInvalida: 'SenhaErrada!1' }
  ```
  Uso: `- runScript: ../../data/test-data.js` e depois `- inputText: ${output.login.senhaInvalida}`.
- Cenários negativos de autenticação usam **credenciais fictícias**, nunca a conta real de teste (bloqueio).
- Dados únicos por execução: `inputRandomEmail`, `inputRandomText`, `evalScript: ${output.ts = Date.now()}`.
- O console mostra a expressão (`${SENHA}`), não o valor, mas **todos** os valores passados com `-e` ou por variável `MAESTRO_*` ficam em texto puro no `maestro.log` e no `commands.json` dos artefatos, inclusive os que o flow não usa. Trate as evidências como sensíveis (veja `execution-reporting.md`).

## Independência e estado
- Cada teste começa de um estado conhecido (`launchApp` com `clearState: true` via subflow), salvo quando o objetivo do teste for justamente a persistência.
- Pré-condições de navegação (por exemplo, estar logado) via **subflow**, nunca via ordem de execução nem chamando outro teste: um teste que faz `runFlow` de outro teste herda os passos e marcadores dele, e a falha é atribuída ao cenário errado.
- Ao alterar o estado do dispositivo (modo avião, orientação, modo escuro), restaure-o no `onFlowComplete` do teste, que roda mesmo quando o teste falha:
  ```yaml
  appId: com.exemplo.app
  name: "LOGIN-008 — Login sem conexão exibe aviso"
  onFlowComplete:
    - setAirplaneMode: disabled
  ---
  - setAirplaneMode: enabled
  # ...
  ```
- **Permissões do Android:** prefira definir o estado com `launchApp` + `permissions:` (ou `setPermissions`) a tocar no diálogo do sistema. O texto e o layout desse diálogo mudam com a versão do Android e com o idioma do dispositivo. Toque no diálogo só quando o próprio diálogo for o objeto do teste.
- `runFlow` com `when` serve para lidar com estados legítimos e variáveis do app (onboarding na primeira execução, popup de permissão). **Não** use para pular um passo que deveria acontecer.

## Antipadrões (não faça)
- `optional: true` em passos que validam comportamento.
- `retry` envolvendo o teste inteiro ou escondendo instabilidade do app (no máximo um bloco pequeno e justificado, com comentário).
- Coordenadas fixas como seletor principal.
- Um YAML gigante com todos os cenários, ou um arquivo por comando.
- Testes que dependem do resultado de outro teste, ou que chamam outro teste com `runFlow`.
- Asserção genérica que sempre passa (elemento que existe em todas as telas, ou que fica atrás de uma sobreposição).
- Asserção de texto que depende do horário, da data ou do idioma do dispositivo.
- `inputText` em campo que pode vir preenchido, sem `eraseText` antes.

## Nomenclatura
- Arquivo: `<func>-<NNN>-<slug>.yaml` (minúsculas, hífen), espelhando o ID do cenário, ou o padrão do projeto.
- `name:` no flow: `"<ID> — <nome do cenário>"`. Sem `:` `/` `\` `*` `?` `"` `<` `>` `|`: o Maestro 2.x cria uma pasta de artefatos com esse nome e, no Windows, aborta antes de executar (`InvalidPathException: Illegal char <:>`). O `name:` também vira `name`/`classname` no JUnit.
- Tags: funcionalidade (`login`), suíte (`smoke`/`regression`), prioridade (`p1`..`p4`), `wip` para o que ainda não está estável. Plataforma (`android`/`ios`) só se o teste for específico de uma.

## Manutenção e escala
- **Subflows por tela ou ação** (abrir app limpo, login, navegar até X) concentram os seletores: quando a tela muda, corrige-se um arquivo.
- **Massa e textos** em arquivos de dados, não espalhados pelos flows.
- **Suítes por tag:** `smoke` curta para cada alteração, `regression` completa para a noite ou antes de liberar versão.
- Ao mudar o app, rode a suíte da funcionalidade e os vizinhos que compartilham subflows. Remova ou funda testes redundantes em vez de acumular.
- Mantenha documentação e flows sincronizados (IDs, títulos e etapas iguais) e revise testes `wip` e rascunhos periodicamente.

## Multiplataforma
Mantenha um teste por cenário. Diferenças pontuais de plataforma com `runFlow` + `when: { platform: iOS }`. Se os seletores divergirem muito, crie subflows específicos por plataforma em `flows/`.
