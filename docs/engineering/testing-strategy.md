# Estratégia de testes — Armazena

[← Índice da documentação](../README.md)

**Situação:** a fundação técnica tem verificações iniciais. As
funcionalidades comerciais ainda não foram implementadas e,
portanto, não foram testadas.

Este documento separa o que **foi realizado** do que está
**planejado**. O código e o pipeline pertencem ao repositório
privado da aplicação; os resultados aqui são os registrados na
documentação pública.

## 1. Princípios

- Verificar o que existe e não antecipar resultados.
- Priorizar riscos para a integridade dos dados e o acesso.
- Combinar verificações automatizadas e manuais.
- Registrar limitações junto com os resultados.

## 2. Testes realizados

### Testes automatizados

Quatro testes iniciais, feitos com o framework de testes do
Django:

| Teste | O que protege |
| --- | --- |
| Modelo personalizado de usuário | O projeto utiliza o modelo de usuário definido |
| Senhas com hash | Senhas não são armazenadas em texto puro |
| Privilégios administrativos | Um usuário não recebe privilégios administrativos automaticamente |
| Permissões por grupos | Um usuário herda as permissões do grupo |

Os quatro foram aprovados nas validações documentadas de
**23/12/2026** e **29/12/2026**.

Em 29/12, eles serviram como **testes de regressão** após as
mudanças no ambiente Docker. Não são testes de segurança Docker
nem de regras comerciais.

### Verificações de qualidade e integração contínua

| Ferramenta ou verificação | Finalidade | Registro |
| --- | --- | --- |
| Ruff | Análise estática e formatação | Aprovado em 29/12 |
| Django system check | Problemas de configuração e de modelos | Sem problemas em 29/12 |
| Verificação de migrations | Alterações de modelo sem migration | Nenhuma pendente em 29/12 |
| pip-audit | Vulnerabilidades conhecidas em dependências | Nenhuma identificada na execução de 29/12 |
| GitHub Actions | Ruff, formatação, verificações do Django, testes com PostgreSQL temporário e pip-audit | Execução validada em 23/12 |

O resultado do `pip-audit` vale para o momento da execução e não
avalia o código da aplicação.

### Validações manuais

- Aplicação das migrations iniciais (entrega de 23/12).
- Persistência dos dados após recriação dos contêineres
  (entrega de 23/12).
- Login administrativo no ambiente de desenvolvimento
  (23/12 e 29/12).

O acesso a partir de outro dispositivo na rede local não carregou
completamente em 23/12. A causa não foi identificada e o ponto
segue pendente.

### Backup e restauração

| Data | O que foi feito | Alcance |
| --- | --- | --- |
| 23/12/2026 | Teste manual básico de backup e restauração em banco separado | Não equivale a teste de recuperação de desastres |
| 29/12/2026 | Backup criado e leitura verificada com `pg_restore` | **A restauração desse arquivo não foi testada** |

Ler um backup não comprova que ele pode ser restaurado.

## 3. Testes planejados

Nenhum item abaixo foi executado.

| Área | O que deverá ser verificado |
| --- | --- |
| Regras comerciais | Estoque, validade por lote, vendas e fiados, após a confirmação das regras |
| Integração entre vendas e estoque | Uma venda confirmada reflete corretamente no estoque |
| Consistência transacional e concorrência | Falhas não deixam registros parciais; vendas simultâneas não corrompem o saldo |
| Autorização operacional | Cada perfil executa somente as operações permitidas |
| Continuidade sem internet externa | Operações essenciais em cenário controlado, com servidor e rede local ativos |
| Recuperação de dados | Restauração em ambiente separado e conferência dos dados |

Os testes deverão acompanhar a implementação de cada
funcionalidade, a partir dos critérios de aceitação. Exemplos
ilustrativos dessa relação estão na
[engenharia de requisitos](requirements-overview.md#7-rastreabilidade).

## 4. Limites

Não há medição de cobertura publicada. As verificações atuais não
demonstram prontidão para produção, segurança completa,
continuidade operacional nem recuperação de desastres.

## Documentos relacionados

- [Engenharia de requisitos](requirements-overview.md)
- [M03 — Fundação Técnica](m03-fundacao-tecnica.md)
- [Docker Security Hardening](../security/docker-hardening.md)
