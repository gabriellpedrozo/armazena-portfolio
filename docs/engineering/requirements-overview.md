# Engenharia de requisitos — Armazena

[← Índice da documentação](../README.md)

**Situação:** M02 concluído internamente, com validações
comerciais pendentes. M03 em andamento. As funcionalidades
comerciais ainda não foram implementadas.

> Todos os exemplos com identificador `EX-` são **fictícios e
> ilustrativos**. Não são requisitos oficialmente aprovados,
> não descrevem o cliente e não estão implementados.

## 1. Contexto comercial

O Armazena é voltado a pequenos estabelecimentos comerciais, em
que controles manuais ou dispersos podem dificultar o
acompanhamento de produtos, estoque, vendas e informações
administrativas. A proposta é centralizar essas operações em uma
solução simples de usar, com as atividades essenciais
disponíveis mesmo sem internet externa.

## 2. Levantamento e análise

O levantamento e a documentação inicial foram realizados
internamente. A proposta aprovada serve como referência inicial,
mas não é uma especificação técnica completa.

A análise segue estas diretrizes:

- **Priorizar o essencial:** estoque, vendas e fiado foram as
  áreas priorizadas inicialmente.
- **Não transformar suposições em regras:** o que depende de
  confirmação comercial permanece como pendência.
- **Escrever de forma verificável:** cada necessidade deve poder
  ser conferida por um critério de aceitação.
- **Controlar mudanças:** novas solicitações são avaliadas por
  necessidade, complexidade, impacto e viabilidade.

## 3. Requisitos funcionais (exemplos ilustrativos)

| ID | Requisito fictício |
| --- | --- |
| EX-RF-01 | Registrar entradas de estoque com lote e data de validade |
| EX-RF-02 | Sinalizar lotes próximos do vencimento |
| EX-RF-03 | Registrar uma venda e atualizar o estoque correspondente |
| EX-RF-04 | Registrar uma venda como fiado vinculada a um cliente |
| EX-RF-05 | Restringir o cancelamento de vendas a perfis autorizados |

## 4. Requisitos não funcionais (exemplos ilustrativos)

| ID | Categoria | Requisito fictício |
| --- | --- | --- |
| EX-RNF-01 | Disponibilidade | Permitir o registro de vendas sem internet externa, com servidor e rede local em funcionamento |
| EX-RNF-02 | Integridade | Não manter venda registrada parcialmente após uma falha |
| EX-RNF-03 | Segurança | Exigir autenticação para acessar as operações |

Metas numéricas, como tempo de resposta, não são apresentadas
porque dependem de análise e medição.

## 5. Regras de negócio (exemplos ilustrativos)

| ID | Regra fictícia |
| --- | --- |
| EX-RN-01 | Um lote vencido não pode ser vendido |
| EX-RN-02 | A baixa de estoque considera primeiro o lote válido com vencimento mais próximo |
| EX-RN-03 | Toda venda fiado exige um cliente identificado |
| EX-RN-04 | O cancelamento de uma venda exige permissão específica |

Um requisito descreve o que o sistema deve fazer ou garantir;
uma regra de negócio define a condição que a operação precisa
respeitar.

## 6. Critérios de aceitação (exemplos ilustrativos)

Os critérios descrevem uma situação inicial, uma ação e o
resultado observável.

**EX-CA-01 — Lote vencido**

- **Dado** um produto fictício cujo único lote está vencido,
- **quando** o operador tentar vendê-lo,
- **então** a venda é recusada e o estoque não muda.

**EX-CA-02 — Venda sem permissão de cancelamento**

- **Dado** um usuário fictício sem a permissão de cancelamento,
- **quando** ele tentar cancelar uma venda,
- **então** a operação é negada e a venda permanece registrada.

## 7. Rastreabilidade

O projeto prevê relacionar necessidades, requisitos, tarefas e
casos de teste, para mostrar a origem de cada funcionalidade e o
que precisa ser revisto quando algo muda. A tabela abaixo é uma
**ilustração do formato**: nenhum dos testes listados foi
implementado ou executado.

| Requisito / regra | Critério de aceitação | Teste previsto |
| --- | --- | --- |
| EX-RF-01 — entrada por lote | Lote e validade ficam associados ao produto | Regra de negócio: registro de entrada |
| EX-RN-01 — lote vencido | Venda recusada, sem alterar o estoque (EX-CA-01) | Regra de negócio: venda de lote vencido |
| EX-RF-03 — venda e estoque | Venda e baixa são confirmadas juntas | Integração entre vendas e estoque |
| EX-RNF-02 — integridade | Falha no meio da operação não deixa registro parcial | Consistência transacional |
| EX-RN-03 — fiado | Venda fiado sem cliente é recusada | Regra de negócio: fiado |
| EX-RN-04 — cancelamento | Usuário sem permissão é impedido (EX-CA-02) | Autorização operacional |
| EX-RNF-01 — sem internet | Venda concluída com a conexão externa desligada | Continuidade em cenário controlado |

A forma de executar esses testes é tratada na
[estratégia de testes](testing-strategy.md).

## 8. Validações comerciais pendentes

As regras operacionais ainda precisam ser confirmadas antes de
orientar a implementação. Exemplos ilustrativos de perguntas que
uma validação desse tipo deve responder:

- Com que antecedência um lote deve ser sinalizado?
- Há exceções à ordem de baixa por validade?
- O fiado terá limite ou prazo, e quem poderá autorizá-lo?
- Quais perfis poderão cancelar vendas ou ajustar o estoque?
- Quais operações são essenciais durante uma falha de internet?

Até essa confirmação, os pontos pendentes não devem ser tratados
como regras aprovadas.

## Documentos relacionados

- [Estratégia de testes](testing-strategy.md)
- [Metodologia de desenvolvimento](../overview/development-methodology.md)
- [Arquitetura do Armazena](../architecture/architecture-overview.md)
