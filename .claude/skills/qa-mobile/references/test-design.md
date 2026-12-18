# Planejamento de cenários

Parta do mapa da exploração. Um cenário só existe se testa um risco real. Prefira poucos cenários fortes a muitos redundantes.

## Técnicas a aplicar
- **Partição de equivalência:** um representante por classe (válido, vazio, formato inválido...). Não repita a mesma classe com valores diferentes.
- **Valor limite:** mín−1, mín, máx, máx+1 nos campos com limite conhecido.
- **Tabela de decisão:** quando a combinação de entradas muda o resultado (por exemplo, e-mail válido × senha válida).
- **Transição de estado:** logado/deslogado, online/offline, primeiro acesso/retorno, "manter conectado" marcado/desmarcado.
- **Adivinhação de erro (experiência):** toque duplo no envio, voltar no meio do fluxo, background durante um loading, rotação com o formulário preenchido, sessão expirada.

## Checklist de cobertura (use o que se aplica)
- [ ] Caminho feliz principal
- [ ] Fluxos alternativos (outras entradas para a mesma funcionalidade, atalhos, menu, deep links)
- [ ] Campos obrigatórios
- [ ] Dados inválidos e formatos (máscaras, caracteres não numéricos)
- [ ] Limites de caracteres
- [ ] Mensagens de erro e de sucesso (texto, local e duração)
- [ ] Navegação de ida e volta, incluindo o botão voltar do sistema
- [ ] Persistência (dados mantidos após voltar, reabrir ou matar o app)
- [ ] Sessão (sair da conta, reabrir com e sem "manter conectado", dados que ficam na tela após sair)
- [ ] Interrupção e retomada (background, rotação, perda de rede)
- [ ] Estados vazios, de loading e de erro do servidor
- [ ] Permissões (concedida/negada)
- [ ] Dependência de horário, fuso ou idioma (saudações, datas, moeda)
- [ ] Acessibilidade básica (descrições de ícones, rótulos, estados)
- [ ] Regressão das funcionalidades vizinhas afetadas

## Prioridade (risco = impacto × probabilidade)
| Prioridade | Quando |
|---|---|
| **P1 – Crítica** | Bloqueia o uso principal, envolve dinheiro, segurança ou perda de dados. Entra na suíte `smoke`. |
| **P2 – Alta** | Funcionalidade importante ou validação de regra de negócio. Suíte `regression`. |
| **P3 – Média** | Fluxo alternativo, mensagem secundária, cosmético com impacto. |
| **P4 – Baixa** | Cosmético, raro. Geralmente fica manual. |

## Automatizar ou não
Automatize o que é repetível, determinístico e valioso em regressão. Deixe manual (e diga o motivo) quando: envolve pagamento ou dados reais; depende de SMS, e-mail, biometria ou captcha; o resultado é puramente visual e subjetivo; o custo de manter supera o risco; a regra de negócio ainda não foi confirmada (registre o cenário como rascunho).

## Dados de teste
- Credenciais válidas sempre por variável de ambiente ou segredo da pipeline, nunca no YAML.
- **Cenários negativos de autenticação usam credenciais fictícias** (usuário inexistente, documento com dígito verificador inválido). Senha errada repetida numa conta real pode bloqueá-la e derrubar toda a suíte.
- Massa não sensível em arquivo de dados versionado (veja `maestro.md`); dados únicos por execução quando o teste cria registros.

## Formato de cada cenário
IDs no formato `<FUNC>-<NNN>` (por exemplo, `LOGIN-001`), estáveis: nunca reaproveite um ID removido. Se o projeto tiver formato próprio de documentação (YAML, planilha, ferramenta de gestão), use o dele com os mesmos campos.

```markdown
### LOGIN-002 — Login com credenciais inválidas exibe erro
- **Objetivo:** garantir que credenciais inválidas não autenticam e que o usuário é informado.
- **Prioridade:** P1 · **Tipo:** negativo · **Automação:** sim → tests/login/login-002-credenciais-invalidas.yaml
- **Pré-condições:** app sem sessão ativa.
- **Dados:** usuário fictício e senha "SenhaErrada!1" (data/test-data.js); nunca a conta real de teste.
- **Passos:** 1. Abrir o app  2. Preencher usuário  3. Preencher senha  4. Tocar em Entrar
- **Resultado esperado:** mensagem "E-mail ou senha incorretos" visível; permanece na tela de Login; campo de senha limpo (confirmar regra).
- **Critério de aprovação:** todas as asserções do resultado esperado passam; a Home não é exibida.
```

Quando o resultado esperado depende de uma regra que a interface não revela (por exemplo, "a senha deve ser limpa após erro?"), marque **(confirmar regra)** e pergunte ao usuário. Não transforme o comportamento atual em regra por conta própria. Um rótulo explícito da interface (por exemplo, "Manter conectado") pode servir de base, desde que a suposição fique registrada. Ambiguidade só de escopo (por exemplo, "voltar" pelo botão da tela ou pelo botão do sistema?) sem como perguntar: cubra os dois caminhos e registre a interpretação.

## Entrega da etapa
Tabela-resumo (ID, nome, prioridade, tipo, automatizar?) + os cenários detalhados no formato de documentação do projeto (ou em `docs/<funcionalidade>.md`, seção **Cenários**). Se o usuário pediu o ciclo completo, siga para a automação. Pare apenas se houver uma pergunta de regra de negócio que mude o resultado esperado de um cenário P1/P2; os demais itens marcados **(confirmar regra)** seguem com a suposição registrada.
