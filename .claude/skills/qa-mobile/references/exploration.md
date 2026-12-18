# Exploração do aplicativo

Objetivo: entender como o app funciona **antes** de escrever qualquer teste. Ao final, você deve conseguir explicar cada tela, o que cada elemento faz e quais regras a interface revela.

## Preparação
1. `list_devices` → escolha o `device_id`. Sem dispositivo ligado, peça ao usuário para iniciar um emulador ou conectar um aparelho. `maestro start-device` cria um emulador, mas só use com autorização.
2. Confirme que o app está instalado. Android: `adb shell pm list packages | findstr <parte-do-nome>` (Windows) ou `grep` no lugar de `findstr`. Se houver APK e o usuário autorizar, instale com `adb install <apk>`.
3. Abra o app em estado conhecido:
   ```yaml
   appId: com.exemplo.app
   ---
   - launchApp:
       clearState: true   # só se for aceitável perder os dados locais do app em teste
   ```
   No MCP, use `run` com o YAML inline. Se `clearState` puder apagar algo importante (sessão de usuário real, por exemplo), pergunte antes.

## Ciclo por tela (repita para cada tela)
1. **Observe:** use `inspect_screen` (estrutura e IDs) e `take_screenshot` (aparência). O texto de cada elemento vem **sempre** da hierarquia, nunca da imagem.
2. **Mapeie:** anote cada elemento interativo e informativo:
   - `rid` → vira `id:` no Maestro. `txt` → vira `text:`. `a11y` (content-desc/accessibilityText) → vira `text:`. `hint` é o placeholder.
   - As chaves abreviadas (`rid`, `txt`, `a11y`, `cls`...) **não** são seletores válidos. Copie os valores literalmente.
   - O `text:` do Maestro é uma regex de string inteira, sem diferenciar maiúsculas: texto parcial não casa. Use o texto completo ou uma âncora como `"Bem-vindo.*"`.
3. **Interaja com propósito:** uma ação por vez via `run` + YAML inline, e `inspect_screen` depois de cada ação para ver o que mudou:
   ```yaml
   appId: com.exemplo.app
   ---
   - tapOn:
       id: "btn_entrar"
   ```
4. **Registre o efeito:** navegação, mensagem, mudança de estado (botão habilitado, campo com erro), loading, teclado.
5. Volte ao estado anterior (`back` no Android, botão de voltar da UI, ou `launchApp`) e siga para o próximo elemento.

## O que investigar em formulários e campos
- Obrigatoriedade: enviar vazio, preencher só um campo.
- Formato: e-mail inválido, letras em campo numérico, espaços nas pontas, caracteres especiais. O `inputText` do Android não aceita unicode: registre essa limitação em vez de forçar.
- Limites: tamanho mínimo e máximo. O campo trunca? Mostra contador? Aceita colar além do limite?
- Momento da validação: ao digitar, ao perder o foco ou ao enviar?
- Mensagens: texto exato, onde aparece, se some ao corrigir.
- Estado do botão de envio: desabilitado até o formulário ficar válido? Pode ser tocado duas vezes?
- Campo de senha: mascarado? Existe o botão de mostrar e esconder?

## Comportamentos de app que vale sondar (se seguro)
- Voltar com o botão do sistema no meio de um fluxo.
- Rotação (`setOrientation`), se o app suportar.
- Ir para o background e voltar (`pressKey: Home` + `launchApp` com `stopApp: false`), e matar o processo (`killApp`).
- Sem rede (`setAirplaneMode: enabled`, só Android): **sempre** devolva para `disabled` ao final.
- Permissões negadas (`launchApp` com `permissions:`).

## Limites de segurança durante a exploração
- Não conclua compras, pagamentos, envios para terceiros, exclusões de conta nem alterações de dados reais sem autorização explícita. Pare na tela de confirmação e registre.
- Não use credenciais reais que não foram fornecidas para teste.
- Se aparecer algo inesperado (crash, tela em branco, erro do servidor), capture evidência na hora: `take_screenshot` e, no Android, `adb logcat -d -t 200`.

## Testabilidade
Registre os elementos **sem ID** ou com ID genérico/dinâmico (`view123`, IDs que mudam a cada build) e os que só são encontráveis por índice ou coordenada. Eles viram recomendações para o time de desenvolvimento (por exemplo, `testID` no React Native, `Modifier.testTag` + `testTagsAsResourceId` no Compose, `accessibilityIdentifier` no iOS).

## Registro da exploração
Salve em `docs/<funcionalidade>.md` da suíte (veja `maestro.md`), seção **Mapa da funcionalidade**:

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
Telas exploradas, fluxos principais e alternativos, validações, mensagens, possíveis cenários negativos, problemas encontrados, lacunas de testabilidade e **perguntas que bloqueiam o planejamento**.
