# Instruções locais do projeto (`QA-MOBILE.md`)

A skill é genérica. O que é específico de um projeto (pastas, convenção de IDs, formato de documentação, scripts, relatórios, pipeline, contas de teste, armadilhas conhecidas do app) fica num arquivo **`QA-MOBILE.md`** dentro do próprio projeto, na raiz do repositório ou na pasta da suíte Maestro. A skill lê esse arquivo antes da Etapa 1, e ele prevalece sobre os exemplos genéricos.

Regras:
- Nunca copie informação de um projeto para os arquivos da skill. Melhorias genéricas descobertas num projeto (um comportamento do Maestro, uma boa prática) vão para a skill; o resto fica no `QA-MOBILE.md`.
- Escreva só o que é verdade no projeto e foi verificado (caminhos existentes, comandos que rodam). Não copie segredos nem dados pessoais.
- Atualize o arquivo quando uma convenção mudar ou quando uma armadilha nova for descoberta.
- Mantenha curto: aponte para o README e para os documentos que já existem em vez de repeti-los.

## Modelo

```markdown
# QA-MOBILE — instruções locais para a skill qa-mobile

## Mapa: skill → projeto
| Na skill (genérico) | Neste projeto |
|---|---|
| suíte `mobile-tests/` | <pasta da suíte> |
| `tests/<func>/` (cenários) | <onde ficam os testes> |
| `flows/` (subflows) | <onde ficam os subflows; quais já existem: login, abrir app limpo...> |
| `data/test-data.js` | <onde fica a massa não sensível> |
| `docs/<funcionalidade>.md` | <formato e local da documentação dos cenários> |
| `reports/<ts>/` | <onde ficam relatórios e evidências; quando são criados> |
| `maestro test ...` | <comando do projeto para executar: tudo, um cenário, um módulo, por tag> |

## Convenções obrigatórias
- IDs de tela: <padrão, por exemplo `<tela>-<elemento>`; exemplos reais>
- ID e nome dos cenários: <formato do `name:` e do ID; caracteres proibidos>
- Etapas: <como marcar etapas no flow para o relatório (label, marcador)>
- Pré-condição: <ex.: login é o passo 01 próprio, via subflow, e depois espera-se o elemento X>
- Tags: <tags de módulo, smoke, prioridade, wip; tags da skill que o projeto NÃO usa>
- Documentação: <campos obrigatórios, ciclo de status e critério de cada mudança, validação automática>
- Campos do cenário: <como os campos da skill (ID/nome, objetivo, pré-condições, dados, passos, resultado esperado, critério de aprovação, itens a confirmar) viram campos do formato do projeto>
- Estabilidade: <quantas execuções aprovadas seguidas antes de considerar o teste estável (a skill usa 2)>
- Resultados: <onde registrar a última execução e o índice de status, ou "não há: só no relatório final">

## Variáveis e dados
- <variáveis que chegam aos flows e como: .env, -e, pipeline>
- <contas de teste e restrições: o que nunca fazer com a conta real>
- <massa fictícia para cenários negativos>

## Execução e evidências
- <comandos: validar sintaxe, validar documentação, testes do gerador de relatório>
- <como explorar com credenciais sem deixar segredos nos artefatos (script do projeto, pasta temporária)>
- <layout real dos artefatos e onde fica o relatório Markdown>
- <mascaramento de segredos/dados pessoais e o que não é mascarado>

## Ambiente local e CI
- <emulador/AVD, caminho do adb, APK, timeouts>
- <pipeline: arquivo, etapas, artefatos publicados>

## Armadilhas conhecidas do app
- <comportamentos que já enganaram testes: textos dependentes de horário, sobreposições, mensagens passageiras...>
```
