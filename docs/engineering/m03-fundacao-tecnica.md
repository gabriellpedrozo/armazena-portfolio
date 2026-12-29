# M03 — Entrega inicial da fundação técnica

**Projeto:** Armazena — Sistema Integrado de Gestão Comercial
**Conclusão da entrega inicial:** 23/12/2026
**Situação:** Fundação técnica inicial concluída e integrada à branch principal

> A conclusão registrada aqui corresponde à entrega inicial da
> fundação técnica dentro do M03. O marco segue em andamento,
> com as atividades de arquitetura e prototipação.

## Contexto

Após as etapas de levantamento de requisitos e definição
arquitetural, o projeto avançou para a construção de sua
fundação técnica.

O objetivo deste marco foi estabelecer um ambiente organizado,
testável e versionado, capaz de sustentar o desenvolvimento
incremental de um sistema de gestão comercial.

Nenhuma funcionalidade comercial foi considerada pronta
nesta etapa.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| Python 3.14 | Linguagem de programação |
| Django 5.2 | Framework web |
| PostgreSQL 18 | Banco de dados relacional |
| Docker Compose | Ambiente de desenvolvimento |
| Git e GitHub | Versionamento e revisão |
| GitHub Actions | Integração contínua |
| Ruff | Análise estática e formatação |
| pip-audit | Auditoria de dependências |

## Principais implementações

### Estrutura da aplicação

- Projeto Django organizado para evolução modular.
- Configurações separadas por ambiente.
- Integração com PostgreSQL.
- Ambiente reproduzível com Docker Compose.
- Preparação da estrutura de aplicações e arquivos estáticos.

### Identidade e autenticação

- Modelo personalizado de usuário criado antes das migrações.
- Integração com o sistema de autenticação do Django.
- Administração de usuários.
- Estrutura inicial para grupos e permissões.

### Qualidade e testes

Foram implementados quatro testes automatizados para verificar:

1. Utilização do modelo personalizado de usuário.
2. Armazenamento de senhas com hash.
3. Ausência de privilégios administrativos automáticos.
4. Herança de permissões por grupos.

Os quatro testes foram aprovados.

### Integração contínua

Foi configurado um pipeline no GitHub Actions para executar:

- Análise estática com Ruff.
- Verificação de formatação.
- Verificações de configuração do Django.
- Testes automatizados com PostgreSQL temporário.
- Auditoria das dependências com pip-audit.

A execução do pipeline foi validada com sucesso no GitHub.

## Validações complementares

- Aplicação das migrações iniciais.
- Persistência de dados após recriação dos contêineres.
- Acesso administrativo em ambiente de desenvolvimento.
- Teste manual básico de backup e restauração em banco separado.
- Reconstrução da imagem Docker após ajustes de segurança.

Essas verificações não substituem testes completos de
integração, segurança e recuperação de desastres.

## Segurança desde a fundação

Foram adotadas medidas iniciais como:

- Separação de configurações por ambiente.
- Exclusão de arquivos sensíveis do versionamento.
- Proteção do contexto de build Docker.
- Utilização dos mecanismos de autenticação do Django.
- Verificações automatizadas de dependências.

Configurações definitivas de produção, acesso remoto,
backups automatizados e validações completas de continuidade
operacional permanecem como atividades futuras.

## Desafios e aprendizados

Um dos desafios foi a validação do acesso à aplicação
a partir de outro dispositivo na rede local.

O comportamento observado não pôde ser completamente
esclarecido nesta etapa. A limitação foi registrada
para investigação posterior, sem considerá-la resolvida.

O desenvolvimento também proporcionou experiência prática
em configuração de ambientes, migrações, permissões,
testes, integração contínua, revisão de código e Git.

## Processo de engenharia

O trabalho foi organizado em branch específica,
com commits incrementais, Pull Request, verificações
automatizadas e integração à branch principal.

As decisões e os resultados foram documentados,
incluindo limitações e pendências.

## Utilização de inteligência artificial

Ferramentas de IA foram utilizadas como apoio ao
planejamento, aprendizado, elaboração de código,
documentação e revisão.

A execução dos comandos, análise dos resultados,
validações e integração do trabalho foram acompanhadas
pelo desenvolvedor.

## Resultado

Esta entrega do M03 estabeleceu a fundação inicial do Armazena,
com ambiente funcional, autenticação básica,
testes automatizados e integração contínua.

**Próximas atividades previstas na época da entrega:** preparação do fluxo de desenvolvimento
assistido por IA e implementação incremental dos
primeiros módulos comerciais.

---

Este documento apresenta somente informações técnicas
adequadas à divulgação pública. O código-fonte completo
é mantido em repositório privado.
