<div align="center">

# Armazena

**Sistema Integrado de Gestão Comercial**

*Seu comércio, sob controle.*

![Marco atual: M03 em andamento](https://img.shields.io/badge/M03-em%20andamento-blue?style=flat-square)
![Python 3.14](https://img.shields.io/badge/Python-3.14-555?style=flat-square&logo=python&logoColor=white)
![Django 5.2](https://img.shields.io/badge/Django-5.2-555?style=flat-square&logo=django&logoColor=white)
![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18-555?style=flat-square&logo=postgresql&logoColor=white)
![Docker no ambiente de desenvolvimento](https://img.shields.io/badge/Docker-desenvolvimento-555?style=flat-square&logo=docker&logoColor=white)

[Arquitetura](docs/architecture/architecture-overview.md) ·
[Docker Security Hardening](docs/security/docker-hardening.md) ·
[Engenharia de requisitos](docs/engineering/requirements-overview.md) ·
[Estratégia de testes](docs/engineering/testing-strategy.md)

</div>

---

O Armazena é um sistema de gestão comercial em desenvolvimento
para pequenos estabelecimentos. Busca substituir controles
dispersos ou manuais pela centralização de estoque, vendas e
informações administrativas, com o objetivo de manter as
operações essenciais disponíveis durante interrupções da
internet. Esse funcionamento ainda não foi validado.

Parte de necessidades reais e tem objetivos comerciais,
educacionais e profissionais.

Este repositório é o portfólio público do projeto: reúne
documentação, decisões técnicas e registros de evolução.
O código-fonte é mantido em um repositório privado.

## Status atual

> **Dezembro de 2026 — arquitetura e prototipação (M03) em andamento.**
>
> A fundação técnica inicial foi entregue em 23/12/2026.
> As funcionalidades comerciais ainda não foram implementadas,
> e o sistema não está pronto para produção.

## Problema e proposta

Controles manuais podem dificultar o acompanhamento de produtos,
vendas, estoque e informações administrativas. O Armazena busca
centralizar essas operações em uma solução de fácil utilização,
adequada ao contexto do pequeno comércio.

O principal requisito arquitetural é a continuidade operacional:
as operações essenciais deverão funcionar em um **núcleo local**,
sem depender de conexão externa com a internet. Esse é um
objetivo de projeto, **ainda sujeito a testes**.

## O que já foi desenvolvido

- Fundação Django integrada ao PostgreSQL.
- Modelo personalizado de usuário e autenticação administrativa inicial.
- Estrutura inicial de grupos e permissões.
- Configurações separadas por ambiente.
- Ambiente de desenvolvimento com Docker Compose.
- Quatro testes automatizados iniciais.
- Integração contínua com GitHub Actions, Ruff e pip-audit.
- Validação inicial de persistência e teste manual básico
  de backup e restauração.

Detalhes, resultados e limitações:
[M03 — Fundação Técnica](docs/engineering/m03-fundacao-tecnica.md).

## Arquitetura e tecnologias

**Arquitetura proposta** — a fundação Django e PostgreSQL existe;
os módulos comerciais e a operação sem internet ainda não.

```mermaid
flowchart TB
    USUARIO(["Usuário"]) --> NAVEGADOR["Navegador"]
    subgraph NUCLEO["Núcleo operacional local (proposto)"]
        APP["Django: monólito modular"] --> BANCO[("PostgreSQL")]
    end
    NAVEGADOR --> APP
```

Diagramas e detalhes:
[Arquitetura do Armazena](docs/architecture/architecture-overview.md).

| Situação | Itens |
| --- | --- |
| Em uso | Python 3.14, Django 5.2, PostgreSQL 18, Docker Compose (desenvolvimento) |
| Qualidade e versionamento | Testes do Django, Ruff, pip-audit, Git, GitHub Actions |
| Direção arquitetural | Monólito modular, Django Templates, Bootstrap, JavaScript simples, núcleo operacional local |
| Em avaliação | HTMX, Docker em produção, acesso remoto por solução privada |

A infraestrutura de produção ainda será definida e validada.
O raciocínio por trás das escolhas está em
[Decisões tecnológicas e direção arquitetural](docs/engineering/decisoes-tecnologicas.md).

## Funcionalidades planejadas

- Cadastro de produtos e gerenciamento de preços.
- Controle de estoque e validade por lote.
- Frente de caixa e registro de vendas.
- Clientes e controle de fiados.
- Fornecedores e despesas.
- Relatórios gerenciais.
- Usuários e permissões operacionais.
- Backups e recuperação de dados.

## Roadmap

| Marco | Etapa | Situação |
| --- | --- | --- |
| M01 | Fundação do projeto | Concluído |
| M02 | Engenharia de requisitos | Concluído internamente; validações comerciais pendentes |
| M03 | Arquitetura e prototipação | Em andamento; fundação técnica inicial entregue |
| M04 | Primeiro módulo comercial | Planejamento pendente |
| Futuro | Integrações, testes operacionais e implantação | Planejado |

Os próximos passos são o refinamento da arquitetura, a
prototipação e o planejamento dos primeiros módulos comerciais.

## Segurança e qualidade

Desde a fundação, o projeto adota hash de senhas pelos mecanismos
do Django, exclusão de arquivos sensíveis do versionamento,
proteção do contexto de build Docker e verificação automatizada
de dependências. O trabalho técnico passa por branch específica,
Pull Request e verificações automatizadas antes da integração.
As verificações com GitHub Actions, Ruff e pip-audit pertencem
ao desenvolvimento da aplicação, mantida em repositório privado.

Essas medidas são iniciais. Backups automatizados, configurações
de produção, acesso remoto e testes completos de segurança,
recuperação e continuidade ainda são atividades futuras.

**Estudo de caso:**
[Docker Security Hardening](docs/security/docker-hardening.md) —
restrições aplicadas ao ambiente de desenvolvimento em
29/12/2026, com trade-offs, validações e limitações.

## Documentação

- [Índice da documentação](docs/README.md)
- [Visão geral do projeto](docs/overview/project-overview.md)
- [Metodologia de desenvolvimento](docs/overview/development-methodology.md)
- [Engenharia de requisitos](docs/engineering/requirements-overview.md)
- [Estratégia de testes](docs/engineering/testing-strategy.md)
- [Diário de desenvolvimento](docs/development-log/README.md)

## Desenvolvimento assistido por IA

Ferramentas de inteligência artificial são utilizadas como apoio
ao planejamento, aprendizado, elaboração de código, documentação
e revisão. Sugestões não são consideradas corretas
automaticamente: a análise, a validação e a decisão de integrar
permanecem sob responsabilidade do desenvolvedor.

## Confidencialidade e propriedade intelectual

A identidade do cliente e dados pessoais, comerciais ou
financeiros não são divulgados. Demonstrações públicas usarão
exclusivamente dados fictícios. Consulte as
[diretrizes de privacidade e publicação](docs/overview/privacy-and-publication.md).

Armazena — 2026. A disponibilização pública desta documentação
não representa a concessão de uma licença aberta sobre o software.

## Desenvolvedor

**Gabriel Pedrozo Ribeiro** — estudante de Sistemas de Informação
na Universidade Federal de Lavras (UFLA).

No Armazena, participa do levantamento de requisitos, das
decisões de arquitetura, da execução e validação do trabalho
técnico, do versionamento e da documentação. O projeto é também
um espaço de aprendizado prático em engenharia de software e
relacionamento com clientes.
