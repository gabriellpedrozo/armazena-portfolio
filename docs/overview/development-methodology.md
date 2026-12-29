
# Metodologia de desenvolvimento — Armazena

## Objetivo

Organizar o desenvolvimento do Armazena
seguindo práticas de engenharia de software,
documentação contínua e controle de qualidade.

## Engenharia de requisitos

O levantamento e a documentação inicial dos requisitos
foram realizados internamente. Determinadas validações
comerciais permanecem pendentes.

As necessidades identificadas são transformadas em
requisitos verificáveis. O processo prevê a documentação de:

- Requisitos funcionais.
- Requisitos não funcionais.
- Regras de negócio.
- Critérios de aceitação.
- Dependências e restrições.

## Decisões arquiteturais

As decisões técnicas relevantes serão registradas
por meio de Architecture Decision Records (ADRs).

Os registros deverão apresentar:

- Contexto.
- Alternativas avaliadas.
- Justificativa da decisão.
- Consequências e limitações.
- Estratégias de validação.

## Rastreabilidade

O projeto prevê relacionar necessidades,
requisitos, tarefas de desenvolvimento
e casos de teste.

O objetivo é facilitar a compreensão da origem
e da finalidade das funcionalidades.

## Controle de versões

O projeto utiliza Git e GitHub para registrar
e organizar as alterações realizadas.

O fluxo adotado inclui:

- Criação de branches.
- Commits com mensagens descritivas.
- Pull requests.
- Autorrevisão das alterações.
- Verificações automatizadas da aplicação com GitHub Actions.
- Integração à branch principal.

## Qualidade de software

A fundação técnica já conta com quatro testes
automatizados, análise estática e verificação de
formatação com Ruff, auditoria de dependências com
pip-audit e integração contínua. Essa integração
pertence ao desenvolvimento da aplicação, em
repositório privado. Consulte os
[resultados e limitações](../engineering/m03-fundacao-tecnica.md).

Os demais testes serão planejados e documentados
conforme a evolução dos requisitos
e das funcionalidades.

A documentação distinguirá testes planejados
de testes efetivamente executados.

## Controle de mudanças

Novas solicitações serão avaliadas considerando
necessidade, complexidade, impacto e viabilidade.

Alterações não serão apresentadas como
aprovadas sem a confirmação correspondente.

## Diário de desenvolvimento

A evolução profissional será registrada
por meio de relatórios periódicos contendo:

- Atividades realizadas.
- Conhecimentos adquiridos.
- Dificuldades encontradas.
- Soluções aplicadas.
- Decisões técnicas.
- Evidências de desenvolvimento.
- Utilização de inteligência artificial.

## Participação do desenvolvedor

O desenvolvedor participa da organização,
execução, revisão e validação das atividades.

Ferramentas de inteligência artificial são
utilizadas como apoio ao planejamento, aprendizado,
elaboração de código, documentação e revisão.
As sugestões passam por análise e validação antes
de serem integradas.

O objetivo é desenvolver autonomia técnica
e capacidade de manutenção da solução.

## Situação atual

A estrutura documental, o fluxo de versionamento
e os modelos internos de documentação foram
estabelecidos na fase inicial do projeto.

Em dezembro de 2026, o projeto está no M03
(arquitetura e prototipação), com a fundação
técnica inicial entregue.

A aplicação dos modelos acompanhará
o desenvolvimento das funcionalidades.

A existência desses modelos não representa
a implementação ou validação do sistema.

## Confidencialidade

A documentação pública respeita as
[diretrizes de privacidade e publicação](privacy-and-publication.md).

---

Gabriel Pedrozo Ribeiro

Projeto Armazena — Dezembro de 2026.
