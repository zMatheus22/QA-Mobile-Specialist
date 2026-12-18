# Planejamento de cenários

Parta do mapa da exploração. Um cenário só existe se testa um risco real. Prefira poucos cenários fortes a muitos redundantes.

## Técnicas a aplicar
- **Partição de equivalência:** um representante por classe (válido, vazio, formato inválido...). Não repita a mesma classe com valores diferentes.
- **Valor limite:** mín−1, mín, máx, máx+1 nos campos com limite conhecido.
- **Tabela de decisão:** quando a combinação de entradas muda o resultado (por exemplo, e-mail válido × senha válida).
- **Transição de estado:** logado/deslogado, online/offline, primeiro acesso/retorno.
- **Adivinhação de erro (experiência):** toque duplo no envio, voltar no meio do fluxo, background durante um loading, rotação com o formulário preenchido, sessão expirada.

## Checklist de cobertura (use o que se aplica)
- [ ] Caminho feliz principal
- [ ] Fluxos alternativos (outras entradas para a mesma funcionalidade, atalhos, deep links)
- [ ] Campos obrigatórios
- [ ] Dados inválidos e formatos
- [ ] Limites de caracteres
- [ ] Mensagens de erro e de sucesso (texto e local)
- [ ] Navegação de ida e volta, incluindo o botão voltar do sistema
- [ ] Persistência (dados mantidos após voltar, reabrir ou matar o app)
- [ ] Interrupção e retomada (background, rotação, perda de rede)
- [ ] Estados vazios, de loading e de erro do servidor
- [ ] Permissões (concedida/negada)
- [ ] Regressão das funcionalidades vizinhas afetadas

## Prioridade (risco = impacto × probabilidade)
| Prioridade | Quando |
|---|---|
| **P1 – Crítica** | Bloqueia o uso principal, envolve dinheiro, segurança ou perda de dados. Entra na suíte `smoke`. |
| **P2 – Alta** | Funcionalidade importante ou validação de regra de negócio. Suíte `regression`. |
| **P3 – Média** | Fluxo alternativo, mensagem secundária, cosmético com impacto. |
| **P4 – Baixa** | Cosmético, raro. Geralmente fica manual. |

## Automatizar ou não
Automatize o que é repetível, determinístico e valioso em regressão. Deixe manual (e diga o motivo) quando: envolve pagamento ou dados reais; depende de SMS, e-mail, biometria ou captcha; o resultado é puramente visual e subjetivo; o custo de manter supera o risco.

## Formato de cada cenário
IDs no formato `<FUNC>-<NNN>` (por exemplo, `LOGIN-001`), estáveis: nunca reaproveite um ID removido.

```markdown
### LOGIN-002 — Login com senha inválida exibe erro
- **Objetivo:** garantir que credenciais inválidas não autenticam e que o usuário é informado.
- **Prioridade:** P1 · **Tipo:** negativo · **Automação:** sim → tests/login/login-002-senha-invalida.yaml
- **Pré-condições:** app sem sessão ativa; usuário de teste existente.
- **Dados:** e-mail = ${TEST_USER_EMAIL}; senha = "SenhaErrada!1"
- **Passos:** 1. Abrir o app  2. Preencher e-mail  3. Preencher senha inválida  4. Tocar em Entrar
- **Resultado esperado:** mensagem "E-mail ou senha incorretos" visível; permanece na tela de Login; campo de senha limpo (confirmar regra).
- **Critério de aprovação:** todas as asserções do resultado esperado passam; a Home não é exibida.
```

Quando o resultado esperado depende de uma regra que a interface não revela (por exemplo, "a senha deve ser limpa após erro?"), marque **(confirmar regra)** e pergunte ao usuário. Não transforme o comportamento atual em regra por conta própria.

## Entrega da etapa
Tabela-resumo (ID, nome, prioridade, tipo, automatizar?) + os cenários detalhados no `docs/<funcionalidade>.md`, seção **Cenários**. Se o usuário pediu o ciclo completo, siga para a automação. Pare apenas se houver uma pergunta de regra de negócio que mude o resultado esperado de um cenário P1/P2; os demais itens marcados **(confirmar regra)** seguem com a suposição registrada.
