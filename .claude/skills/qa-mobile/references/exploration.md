# Exploração do aplicativo

Objetivo: entender como o app funciona **antes** de escrever qualquer teste. Ao final, você deve conseguir explicar cada tela, o que cada elemento faz e quais regras a interface revela.

## Preparação
1. `list_devices` → escolha o `device_id`. Sem dispositivo ligado, peça ao usuário para iniciar um emulador ou conectar um aparelho. `maestro start-device` cria um emulador, mas só use com autorização.
2. Confirme que o app está instalado e qual versão: Android `adb shell pm list packages | findstr <parte-do-nome>` (Windows; `grep` no macOS/Linux) e `adb shell dumpsys package <appId> | findstr versionName`. Se houver APK e o usuário autorizar, instale com `adb install -r <apk>`.
3. Abra o app em estado conhecido:
   ```yaml
   appId: com.exemplo.app
   ---
   - launchApp:
       clearState: true   # só se for aceitável perder os dados locais do app em teste
   ```
   No MCP, use `run` com o YAML inline (e `env` para variáveis não sensíveis como `${APP_ID}`: o MCP não lê `.env`, e a resposta devolve os valores de `env`, que entram no histórico da conversa). Se `clearState` puder apagar algo importante (sessão de usuário real, por exemplo), pergunte antes.

## Ciclo por tela (repita para cada tela)
1. **Observe:** use `inspect_screen` (estrutura e IDs) e `take_screenshot` (aparência). O texto de cada elemento vem **sempre** da hierarquia, nunca da imagem.
2. **Mapeie:** anote cada elemento interativo e informativo:
   - `rid` → vira `id:` no Maestro. `txt` → vira `text:`. `a11y` (content-desc/accessibilityText) → vira `text:`. `hint` é o placeholder.
   - As chaves abreviadas (`rid`, `txt`, `a11y`, `cls`...) **não** são seletores válidos. Copie os valores literalmente.
   - O `text:` do Maestro é uma regex de string inteira, sem diferenciar maiúsculas: texto parcial não casa. Use o texto completo ou uma âncora como `"Bem-vindo.*"`.
   - Observe o **padrão de IDs** do app (por exemplo `<tela>-<elemento>`, `btn_<acao>`). Seguir o padrão ajuda a prever IDs de telas novas e a apontar desvios.
3. **Interaja com propósito:** uma ação por vez via `run` + YAML inline, e `inspect_screen` depois de cada ação para ver o que mudou:
   ```yaml
   appId: com.exemplo.app
   ---
   - tapOn:
       id: "btn_entrar"
   ```
4. **Registre o efeito:** navegação, mensagem, mudança de estado (botão habilitado, campo com erro), loading, teclado.
5. Volte ao estado anterior (`back` no Android, botão de voltar da UI, ou `launchApp`) e siga para o próximo elemento.

## Exploração pelo terminal (sem MCP)
- **Tela:** `maestro hierarchy` imprime a hierarquia em JSON; `--compact` imprime CSV. Correspondência com o Maestro: `resource-id` → `id:`; `text` e `accessibilityText` → `text:`; `hintText` é o placeholder. A saída inclui a interface do sistema (barra de status, teclado): filtre pelos IDs e pelo pacote do app.
- Cada chamada da CLI sobe o driver: conte dezenas de segundos por comando. Agrupe várias ações num flow temporário em vez de um comando por vez.
- **Ações:** flow temporário **fora do repositório**, executado com `maestro test <arquivo> --debug-output <pasta temporária>`. Apague a pasta ao terminar: ela guarda em texto puro os valores passados com `-e`. Não use `--test-output-dir` para isso, porque ele também grava um `maestro.log` com esses valores em `~/.maestro/tests/`.
- **Windows:** o console do PowerShell 5.1 pode exibir acentos errado ("Notifica��es"). Isso não é diferença de texto do app: confira no JSON da hierarquia (UTF-8) ou ajuste o console (`chcp 65001`). Salve os YAML em UTF-8.

## Armadilhas de observação (evitam falsos achados)
- **Mensagens passageiras** (toast, snackbar, banner que some em segundos): um `inspect_screen` depois da ação pode chegar tarde. Confirme na mesma execução da ação, com `extendedWaitUntil` logo em seguida:
  ```yaml
  - tapOn:
      id: "btn_entrar"
  - extendedWaitUntil:
      visible: ".*(inv[aá]lid|incorret|erro).*"   # regex ampla para descobrir o texto exato
      timeout: 20000
  ```
- **Ações com atraso** (logout, envio, sincronização sem indicador de progresso): espere o estado final (`extendedWaitUntil`) antes de concluir que "não faz nada". Atraso sem feedback é um achado de UX; ausência de efeito só depois de esperar.
- **Sobreposições** (menu lateral, modal, bottom sheet): a tela de trás costuma continuar na hierarquia. Ver um elemento da tela de trás não prova que a sobreposição fechou: verifique um elemento que só existe na sobreposição.
- **Campos pré-preenchidos:** `inputText` acrescenta ao texto existente. Se o campo pode vir preenchido (credencial lembrada, rascunho), use `eraseText` antes.
- **Anomalia que não se repete:** reproduza antes de registrar. O que não reproduz é "não reproduzido", não bug.
- **Logs ajudam a separar app de backend:** no Android, `adb logcat -d -t 300` (ou filtrado por tag, como `-s ReactNativeJS:*` em apps React Native) mostra erros HTTP e de rede. Não copie tokens nem dados pessoais do log para os registros.

## O que investigar em formulários e campos
- Obrigatoriedade: enviar vazio, preencher só um campo.
- Formato: e-mail inválido, letras em campo numérico, espaços nas pontas, caracteres especiais, máscara (CPF, telefone, data). O `inputText` do Android não aceita unicode: registre essa limitação em vez de forçar.
- Limites: tamanho mínimo e máximo. O campo trunca? Mostra contador? Aceita colar além do limite?
- Momento da validação: ao digitar, ao perder o foco ou ao enviar? No app ou só no servidor?
- Mensagens: texto exato, onde aparece, quanto tempo fica, se some ao corrigir.
- Estado do botão de envio: desabilitado até o formulário ficar válido? Bloqueia toque duplo durante o envio?
- Campo de senha: mascarado? Existe o botão de mostrar e esconder? O valor continua preenchido depois de sair da conta?
- Teclado: autocorreção ligada em campo que não deveria ter (código, usuário)?

## Comportamentos de app que vale sondar (se seguro)
- Voltar com o botão do sistema no meio de um fluxo e na tela inicial.
- Rotação (`setOrientation`), se o app suportar.
- Ir para o background e voltar (`pressKey: Home` + `launchApp` com `stopApp: false`), e matar o processo (`killApp`).
- Sessão: "manter conectado" marcado e desmarcado, reabrir o app, sair da conta.
- Sem rede (`setAirplaneMode: enabled`, só Android): **sempre** devolva para `disabled` ao final. Observe a mensagem e os estados vazios de cada tela.
- Permissões negadas (`launchApp` com `permissions:`).
- Dependência de horário, fuso e idioma (saudações como "Bom dia", datas, moeda). Formatação de moeda costuma usar espaço não separável (U+00A0) entre o símbolo e o valor.

## Limites de segurança durante a exploração
- Não conclua compras, pagamentos, envios para terceiros, exclusões de conta nem alterações de dados reais sem autorização explícita. Pare na tela de confirmação e registre.
- Não use credenciais reais que não foram fornecidas para teste. Para testar credenciais inválidas, use dados fictícios (por exemplo, um CPF com dígito verificador inválido): repetir senha errada numa conta real pode bloqueá-la.
- **Dados pessoais:** telas de perfil e menus mostram nome, documento, e-mail, telefone. Não transcreva esses valores para o mapa, os cenários ou o relatório; use descrições ("CPF do usuário") ou `***`.
- Se aparecer algo inesperado (crash, tela em branco, erro do servidor), capture evidência na hora: `take_screenshot` e, no Android, `adb logcat -d -t 200`.

## Testabilidade e acessibilidade
- Registre os elementos **sem ID** ou com ID genérico/dinâmico (`view123`, IDs que mudam a cada build) e os que só são encontráveis por índice ou coordenada. Eles viram recomendações para o time de desenvolvimento (por exemplo, `testID` no React Native, `Modifier.testTag` + `testTagsAsResourceId` no Compose, `accessibilityIdentifier` no iOS).
- Registre problemas de acessibilidade visíveis na hierarquia: botões de ícone sem descrição (`a11y` vazio), checkbox sem rótulo associado, estado desatualizado (`enabled=false` num botão que funciona), descrições em outro idioma.

## Registro da exploração
Salve no formato de documentação do projeto. Sem formato definido, use `docs/<funcionalidade>.md` da suíte (veja `maestro.md`), seção **Mapa da funcionalidade**:

```markdown
## Mapa da funcionalidade
### Tela: Login
| Elemento | Tipo | Seletor Maestro | Observação |
|---|---|---|---|
| Campo e-mail | input | id: "et_email" | hint "Digite seu e-mail" |
| Botão Entrar | botão | id: "btn_entrar" | desabilitado até preencher os 2 campos |
| Esqueci a senha | link | text: "Esqueci minha senha" | sem ID ⚠️ |

**Validações observadas:** ...
**Mensagens:** "E-mail inválido" (abaixo do campo, ao perder o foco) ...
**Navegação:** Entrar (sucesso) → Home; Esqueci a senha → Recuperação
**Suspeitas / perguntas de negócio:** ...
```

## Resumo para o usuário (fim da etapa)
Telas exploradas, fluxos principais e alternativos, validações, mensagens, possíveis cenários negativos, problemas encontrados (com o que foi e o que não foi reproduzido), lacunas de testabilidade e acessibilidade e **perguntas que bloqueiam o planejamento**.
