# Decisões Tecnológicas e Direção Arquitetural — Armazena

## Visão geral

O Armazena é um projeto de engenharia de software para gestão comercial, pensado inicialmente para atender uma operação real de pequeno porte.

Antes de iniciar a implementação, decidi não tratar a escolha de tecnologias apenas como uma etapa de configuração do projeto.

A definição da stack foi tratada como uma **decisão de engenharia**.

Isso significou avaliar não apenas quais tecnologias seriam capazes de desenvolver o sistema, mas também:

- quais problemas realmente precisavam ser resolvidos;
- qual complexidade cada escolha adicionaria;
- quais responsabilidades de manutenção seriam criadas;
- quais riscos técnicos existiriam;
- quais tecnologias seriam adequadas para uma equipe inicialmente composta por um único desenvolvedor;
- quais decisões poderiam ser adiadas sem prejudicar o projeto;
- quais hipóteses precisariam ser testadas antes de serem consideradas definitivas.

Uma preocupação constante durante essa análise foi evitar dois extremos:

1. escolher tecnologias apenas por familiaridade ou popularidade;
2. introduzir uma arquitetura sofisticada demais para requisitos que ainda não justificavam essa complexidade.

A direção arquitetural resultante prioriza simplicidade operacional, integridade de dados, segurança, testabilidade, manutenção e capacidade de evolução.

Este documento registra a **direção tecnológica inicial** do projeto.

Ele não representa um sistema já concluído, uma infraestrutura já validada ou resultados de testes que ainda não foram executados.

> **Nota de contexto:** algumas decisões descritas como pendentes evoluíram depois deste registro, como o modelo personalizado de usuário e os primeiros testes de persistência e restauração. A situação após a entrega inicial da fundação está em [M03 — Fundação Técnica](m03-fundacao-tecnica.md).

## Evolução das decisões — Dezembro de 2026

Situação em 29/12/2026. As seções numeradas a seguir preservam o
registro original. **Implementado:** em uso na fundação.
**Selecionado:** escolhido, ainda não aplicado. **Planejado:**
previsto, sem definição completa. **Pendente de validação:**
depende de protótipo ou teste.

| Tema | Direção inicial | Situação atual |
| --- | --- | --- |
| Django | Selecionado para o backend | Implementado na [fundação técnica](m03-fundacao-tecnica.md) |
| PostgreSQL | Banco principal | Implementado na [fundação técnica](m03-fundacao-tecnica.md); concorrência pendente de validação |
| Modelo personalizado de usuário | Em avaliação | [Implementado](m03-fundacao-tecnica.md) antes das migrações |
| Docker Compose | Tecnologia candidata | [Implementado em desenvolvimento](m03-fundacao-tecnica.md); produção pendente de validação |
| Segurança Docker | Não detalhada | [Implementada em desenvolvimento](../security/docker-hardening.md) |
| Testes automatizados | Testes desde o início | [Implementados os iniciais](m03-fundacao-tecnica.md); testes de fluxos críticos planejados |
| Ruff | Em consideração | [Implementado](m03-fundacao-tecnica.md) |
| GitHub Actions | Em consideração | [Implementado](m03-fundacao-tecnica.md), sem deploy automático |
| pip-audit | Em consideração | [Implementado](m03-fundacao-tecnica.md) |
| Interface comercial | Django Templates, Bootstrap e JavaScript simples | [Selecionada](../architecture/architecture-overview.md), não implementada; HTMX pendente de validação |
| Infraestrutura de produção | Servidor local com Linux | Linux [selecionado como direção inicial](../architecture/architecture-overview.md); infraestrutura definitiva pendente de validação |
| Operação sem internet | Núcleo operacional local | Núcleo [selecionado](../architecture/architecture-overview.md); funcionamento pendente de validação |

---

# 1. Como conduzi as decisões

Durante a análise, procurei não fazer perguntas como:

> “Qual é a melhor tecnologia?”

Esse tipo de pergunta é genérico demais.

Passei a avaliar questões mais específicas:

- Qual solução é adequada para este sistema?
- Que problema ela resolve?
- Qual dificuldade ela introduz?
- Existe uma solução mais simples?
- Preciso dessa tecnologia agora?
- Conseguirei compreender e manter essa solução?
- O sistema continuará operando caso a internet caia?
- Como essa escolha interfere em segurança e backup?
- Como ela se comportará caso o projeto cresça?
- Estou adicionando tecnologia por necessidade ou apenas por entusiasmo técnico?

Essa mudança de perspectiva foi importante para mim como desenvolvedor.

Em vez de montar uma stack por associação de tecnologias conhecidas, comecei a pensar nas escolhas como **trade-offs de engenharia**.

---

# 2. Critérios utilizados

As decisões iniciais foram avaliadas principalmente pelos seguintes critérios.

## 2.1. Simplicidade

O projeto será inicialmente desenvolvido e mantido principalmente por uma única pessoa.

Por isso, cada serviço, framework e componente adicional representa também:

- algo a aprender;
- algo a configurar;
- algo a atualizar;
- algo que pode falhar;
- algo que precisará ser documentado;
- algo que precisará ser mantido posteriormente.

Minha tendência inicial poderia ser adicionar várias tecnologias modernas ao projeto, mas durante a análise concluí que simplicidade seria uma característica arquitetural importante, e não uma limitação.

---

## 2.2. Integridade dos dados

O sistema trabalhará com informações que possuem relações diretas entre si.

Uma venda poderá afetar, por exemplo:

- estoque;
- caixa;
- histórico;
- cliente;
- fiado;
- relatórios.

Isso exige atenção especial a consistência, concorrência e transações.

Por isso, integridade dos dados teve peso elevado nas decisões relacionadas à arquitetura e ao banco de dados.

---

## 2.3. Operação sem internet

Um requisito importante é que operações essenciais não dependam continuamente de conexão externa.

Isso alterou significativamente a arquitetura.

Em vez de projetar o sistema inicialmente como uma aplicação totalmente dependente de serviços cloud, optei por trabalhar com um **núcleo operacional local**.

A internet poderá complementar o sistema, mas não deverá ser condição para registrar uma venda ou consultar informações essenciais.

---

## 2.4. Manutenibilidade

Uma tecnologia pode ser tecnicamente poderosa e ainda assim ser inadequada se tornar o sistema difícil de manter.

Considerei importante que eu consiga, no futuro:

- compreender a arquitetura;
- localizar problemas;
- modificar regras;
- testar alterações;
- recuperar o sistema após falhas;
- explicar tecnicamente por que determinada decisão foi tomada.

Esse critério também está relacionado ao objetivo acadêmico e profissional do projeto.

---

## 2.5. Segurança

Segurança não foi tratada como uma tecnologia isolada que seria adicionada ao final.

Ela influenciou decisões relacionadas a:

- autenticação;
- permissões;
- banco de dados;
- acesso remoto;
- HTTPS;
- credenciais;
- ambientes;
- dependências;
- backups;
- auditoria;
- acesso a serviços externos.

Ao mesmo tempo, procuro evitar afirmar que o sistema é “seguro” apenas porque utiliza frameworks ou ferramentas conhecidas.

Segurança depende de configuração, implementação, testes, atualização e revisão contínua.

---

# 3. Arquitetura escolhida: monólito modular

A direção inicial escolhida foi um **monólito modular**.

Essa foi uma das decisões mais importantes da análise.

## Por que não começar com microserviços?

O sistema possui módulos diferentes, como:

- vendas;
- estoque;
- caixa;
- clientes;
- fiado;
- financeiro.

Seria possível transformar cada uma dessas áreas em serviços independentes.

Porém, ao analisar o cenário real, concluí que isso criaria uma quantidade significativa de complexidade sem resolver um problema atualmente existente.

Microserviços poderiam introduzir:

- comunicação entre serviços;
- autenticação distribuída;
- múltiplos deploys;
- observabilidade distribuída;
- tratamento de falhas de rede;
- versionamento de APIs;
- maior complexidade operacional;
- mais infraestrutura.

Para uma aplicação inicialmente mantida por um único desenvolvedor, isso seria um custo alto.

Além disso, vendas, estoque, caixa e fiado possuem forte relação entre seus dados.

Um único banco e transações locais simplificam bastante a garantia de consistência.

## Minha decisão

Optei pelo monólito modular porque considero que ele oferece o melhor equilíbrio atual entre:

- simplicidade;
- integração;
- consistência;
- facilidade de implantação;
- capacidade de manutenção.

Porém, fiz uma distinção importante:

**monólito não significa código sem organização.**

Quero evitar que o sistema se transforme em um conjunto de módulos fortemente acoplados.

Por isso, a organização interna deverá ter responsabilidades claras e fronteiras entre os diferentes domínios.

### Status

**Direção mantida.**

Os limites reais entre os módulos ainda serão refinados conforme a modelagem e a implementação avançarem.

---

# 4. Backend: Python e Django

Python e Django foram selecionados como direção inicial para o backend.

Não considerei apenas produtividade.

Procurei entender quais recursos do framework realmente seriam úteis para este projeto.

Django já oferece de forma integrada:

- ORM;
- migrations;
- autenticação;
- usuários;
- grupos;
- permissões;
- forms;
- templates;
- painel administrativo;
- testes;
- mecanismos de segurança do framework.

Para um sistema predominantemente CRUD, mas com regras de negócio importantes, essa integração reduz o número de componentes externos necessários.

Isso foi especialmente relevante porque quero evitar uma arquitetura formada por várias bibliotecas independentes quando o próprio framework já resolve adequadamente diversos problemas.

## Um cuidado importante

Escolher Django não significa colocar toda a lógica dentro de views ou models gigantescos.

Uma das preocupações que identifiquei é justamente evitar transformar conveniência inicial em dificuldade futura de manutenção.

As regras de negócio mais importantes deverão permanecer organizadas e testáveis.

Também não pretendo utilizar o Django Admin como interface automática para tudo.

Ele poderá ser muito útil para administração interna, mas um operador de caixa possui necessidades de velocidade e ergonomia diferentes.

## APIs

Outro ponto que decidi não antecipar foi a criação de uma API REST.

Seria fácil incluir Django REST Framework desde o começo apenas porque ele é amplamente utilizado.

Mas atualmente não existe um consumidor externo que justifique essa camada adicional.

Minha conclusão foi simples:

**uma API deverá existir quando houver um problema que precise dela.**

### Status

**Python e Django: direção mantida.**

**Django REST Framework: decisão adiada.**

---

# 5. Banco de dados: PostgreSQL

PostgreSQL foi escolhido como banco de dados principal.

Essa decisão teve forte relação com a natureza do sistema.

Operações comerciais exigem atenção a:

- consistência;
- integridade;
- concorrência;
- restrições;
- transações;
- recuperação.

PostgreSQL possui suporte robusto para esses aspectos e integração madura com Django.

## O ponto mais importante que aprendi nesta análise

Escolher PostgreSQL não significa que os problemas de concorrência estejam resolvidos.

O banco fornece mecanismos.

A aplicação precisa utilizá-los corretamente.

Por exemplo, duas vendas acontecendo em um intervalo muito próximo podem disputar a atualização do mesmo estoque.

Esse tipo de cenário exigirá decisões sobre:

- transações;
- locks quando necessários;
- constraints;
- sequência das operações;
- tratamento de falhas.

Isso deverá ser testado posteriormente.

### Status

**Direção mantida.**

Os fluxos críticos de concorrência ainda precisam ser projetados e validados.

---

# 6. Frontend: Django Templates, Bootstrap e JavaScript

Uma decisão importante foi **não separar frontend e backend inicialmente**.

Poderia utilizar React, Vue ou outra SPA.

Porém, isso significaria adicionar:

- outro projeto;
- outro ecossistema de dependências;
- comunicação por API;
- autenticação entre aplicações;
- gestão de estado;
- build próprio;
- mais testes;
- mais pontos de falha.

Até o momento, não identifiquei uma necessidade que compense essa complexidade.

Por isso, a direção inicial utiliza:

- Django Templates;
- Bootstrap;
- JavaScript simples.

Essa abordagem permite manter a interface integrada ao backend e evoluir progressivamente.

## Bootstrap

Bootstrap foi escolhido como apoio à responsividade e à construção inicial da interface.

Não significa que toda a identidade visual do sistema ficará limitada aos componentes padrão.

O objetivo é evitar gastar tempo excessivo resolvendo problemas básicos de layout enquanto as regras do sistema ainda estão sendo desenvolvidas.

## HTMX

HTMX é uma tecnologia que considero interessante, principalmente para partes mais dinâmicas do PDV.

Porém, preferi não transformar essa preferência em uma decisão definitiva.

Quero primeiro desenvolver um protótipo e observar se ele realmente:

- reduz JavaScript;
- simplifica a interface;
- melhora o fluxo;
- continua fácil de compreender.

Se a tecnologia não trouxer ganho real, JavaScript simples continua sendo uma alternativa perfeitamente aceitável.

### Status

**Django Templates, Bootstrap e JavaScript simples: mantidos.**

**HTMX: sujeito a protótipo.**

---

# 7. Funcionamento sem internet

Essa é uma das características que mais influenciaram a arquitetura.

O sistema deverá continuar permitindo operações essenciais mesmo quando a internet externa não estiver disponível.

Entre elas estão previstas:

- venda;
- consulta de produtos;
- fechamento de caixa;
- registro de fiado;
- relatórios locais;
- alertas internos.

Por isso, escolhi como princípio que o **núcleo operacional permaneça local**.

Serviços externos poderão existir, mas deverão ser auxiliares.

Essa decisão também ajuda a evitar um problema comum: construir uma aplicação que teoricamente possui interface local, mas depende silenciosamente de recursos externos para funcionar.

Por isso, pretendo evitar, por exemplo, que recursos essenciais da interface dependam exclusivamente de CDNs públicas.

## Limite importante

Também aprendi a diferenciar:

**funcionar sem internet** de **funcionar sem infraestrutura**.

O sistema ainda poderá depender:

- do servidor;
- da rede local;
- de energia;
- do banco de dados.

Esses são outros riscos e deverão ser tratados separadamente.

### Status

**Princípio mantido.**

O funcionamento real sem internet ainda será validado por protótipo e testes.

---

# 8. Linux no servidor

Ubuntu Server LTS foi selecionado como direção inicial para o ambiente servidor.

Os principais motivos foram:

- estabilidade;
- suporte prolongado;
- ampla documentação;
- ecossistema;
- compatibilidade com Django e PostgreSQL;
- administração remota;
- experiência profissional relevante.

Também considero essa decisão importante para meu desenvolvimento como profissional.

Quero compreender não apenas como escrever a aplicação, mas também como ela funciona no ambiente onde será executada.

Isso inclui aprender sobre:

- usuários;
- permissões;
- serviços;
- logs;
- processos;
- atualizações;
- rede;
- segurança.

Ao mesmo tempo, reconheço que Linux adiciona uma responsabilidade operacional real.

Não quero tratar o servidor como uma “caixa preta”.

### Status

**Direção mantida.**

A topologia física do ambiente ainda precisa ser definida.

---

# 9. Docker e Docker Compose

Docker é uma das decisões em que procurei ser mais cauteloso.

Ele pode trazer benefícios claros:

- ambientes reproduzíveis;
- isolamento de componentes;
- facilidade de instalação;
- padronização;
- documentação da infraestrutura.

Uma configuração conceitual poderia incluir:

- aplicação Django;
- PostgreSQL;
- rede interna;
- volumes persistentes.

Porém, containers também criam novas responsabilidades.

Será necessário compreender:

- volumes;
- redes;
- logs;
- reinicialização;
- atualização de imagens;
- persistência;
- recuperação.

Além disso, um ponto importante é:

**volume Docker não é backup.**

Guardar os dados em um volume resolve persistência do container, não recuperação contra perda, corrupção ou exclusão.

Minha opinião atual é que Docker provavelmente poderá ser útil, especialmente pensando em futuras instalações, mas não quero colocar a tecnologia em produção apenas por convenção.

Quero primeiro validar se a operação continua simples e confiável.

### Status

**Tecnologia candidata.**

**Uso em produção sujeito a protótipo.**

---

# 10. Servidor de aplicação e proxy reverso

O servidor de desenvolvimento do Django não deverá ser utilizado em produção.

Entre as alternativas atualmente consideradas estão:

- Gunicorn para execução da aplicação;
- Nginx ou Caddy como proxy reverso.

A função dessa camada será tratar adequadamente aspectos como:

- conexões;
- proxy;
- HTTPS;
- arquivos estáticos;
- logs.

Ainda não considero correto escolher Nginx ou Caddy apenas com base em preferência.

Quero comparar principalmente:

- facilidade de configuração;
- manutenção;
- HTTPS;
- complexidade operacional.

### Status

**Decisão ainda aberta.**

---

# 11. Acesso remoto

O sistema deverá permitir acompanhamento remoto, inclusive por dispositivos móveis.

Entretanto, uma decisão inicial importante foi evitar expor diretamente o servidor local à internet.

A direção considerada é utilizar uma solução de rede privada ou VPN.

Entre as tecnologias que poderão ser avaliadas estão:

- Tailscale;
- WireGuard;
- soluções equivalentes.

Não quero escolher uma delas apenas porque é popular ou fácil de instalar.

A análise deverá considerar:

- segurança;
- facilidade de revogação;
- experiência no celular;
- dependências externas;
- manutenção;
- custo.

### Status

**Princípio mantido.**

**Tecnologia específica ainda depende de protótipo.**

---

# 12. Cloud como recurso auxiliar

Decidi não construir o PDV como uma aplicação dependente de cloud.

A nuvem poderá ser importante para outras funções, como:

- cópia externa;
- notificações;
- monitoramento;
- serviços auxiliares.

Mas essas funções não deverão impedir uma venda caso a internet esteja indisponível.

Essa decisão também evita colocar custo e complexidade de infraestrutura cloud no centro da aplicação antes de existir necessidade.

### Status

**Princípio arquitetural mantido.**

O provedor e os serviços específicos ainda serão definidos.

---

# 13. Backup e recuperação

Backup foi uma das áreas em que procurei evitar uma visão simplista.

Gerar um arquivo automaticamente não significa possuir uma estratégia confiável de backup.

A direção conceitual possui três elementos:

1. backup local;
2. cópia externa independente;
3. testes periódicos de restauração.

O terceiro item é particularmente importante.

Um backup somente é realmente útil se puder ser restaurado.

Ainda precisam ser definidos:

- frequência;
- retenção;
- RPO;
- RTO;
- criptografia;
- ferramenta;
- armazenamento externo;
- monitoramento;
- procedimento de restauração.

Ferramentas como `pg_dump` e `pg_restore` são consideradas hipóteses naturais para estudo, mas ainda não representam uma decisão completa.

### Status

**Princípio mantido.**

**Implementação detalhada pendente.**

Nenhum teste de restauração é considerado concluído nesta etapa.

---

# 14. Segurança como parte da arquitetura

Quero que segurança esteja presente desde a primeira implementação.

Entre as direções iniciais estão:

- autenticação;
- usuários individuais;
- grupos e permissões;
- validação de autorização no backend;
- proteção de credenciais;
- separação entre desenvolvimento e produção;
- dados fictícios durante o desenvolvimento;
- princípio do menor privilégio;
- HTTPS em produção;
- restrição do banco de dados;
- atualização de dependências;
- auditoria de operações críticas;
- backup e recuperação.

Um aprendizado importante durante essa fase foi perceber que escolher Django ou PostgreSQL não torna automaticamente a aplicação segura.

O framework fornece ferramentas.

A segurança dependerá de como essas ferramentas serão utilizadas.

## Modelo de usuário

Também estou avaliando a criação de um modelo personalizado baseado em `AbstractUser`.

Essa é uma decisão que precisa ocorrer cedo, idealmente antes das primeiras migrations relevantes.

Ainda não quero tratá-la como definitiva sem compreender quais informações específicas realmente precisarão fazer parte da identidade dos usuários.

### Status

**Segurança: prioridade desde o início.**

**Modelo definitivo de usuário: pendente.**

---

# 15. Testes desde o início

A estratégia de qualidade prevê testes acompanhando o desenvolvimento.

Quero evitar chegar ao fim do projeto com uma grande aplicação e somente então tentar criar testes.

Entre os tipos planejados estão:

- testes de regras de negócio;
- testes de integração;
- testes de fluxos críticos;
- testes de concorrência;
- testes de restauração;
- testes manuais em ambiente controlado.

O Django Test Framework foi selecionado como base inicial.

Outras ferramentas estão sendo consideradas gradualmente:

- Ruff;
- pip-audit;
- GitHub Actions;
- Playwright, caso testes de interface se tornem necessários.

Minha intenção é não adicionar uma ferramenta apenas para deixar a stack mais completa no papel.

Cada ferramenta deverá trazer uma vantagem concreta.

### Status

**Estratégia de testes mantida.**

Ferramentas adicionais serão adotadas conforme necessidade.

---

# 16. Tecnologias que decidi não adotar agora

Uma parte importante do processo foi registrar não apenas o que escolhi, mas também o que decidi **não utilizar neste momento**.

Entre essas tecnologias estão:

- microserviços;
- Kubernetes;
- React;
- Vue;
- Redis;
- Celery;
- Django REST Framework;
- aplicativo mobile nativo;
- arquitetura multi-tenant;
- alta disponibilidade;
- replicação PostgreSQL;
- PITR;
- infraestrutura cloud completa.

Não considero essas tecnologias ruins.

Em vários cenários elas seriam excelentes escolhas.

Minha decisão foi apenas não pagar antecipadamente pelo custo de uma arquitetura que o projeto ainda não exige.

Esse princípio se tornou uma das ideias centrais desta fase:

> adicionar uma tecnologia significa também assumir sua complexidade.

Se um requisito futuro justificar alguma dessas soluções, a decisão poderá ser revista.

---

# 17. Decisões que ainda precisam de evidência

Evitei transformar incertezas em respostas definitivas.

Alguns pontos ainda deverão ser validados experimentalmente:

| Tema | Próxima validação |
|---|---|
| HTMX | Protótipo do PDV |
| Leitor de código de barras | Teste no fluxo real da interface |
| Docker Compose | Protótipo de implantação |
| Acesso remoto | Protótipo com solução privada |
| Operação sem internet | Teste controlado |
| Concorrência | Simulação de operações simultâneas |
| Backup | Execução e restauração |
| Hardware | Avaliação prática |
| Reinicialização | Testes de recuperação |
| Interface móvel | Validação em dispositivos/telas menores |

Esse ponto é importante para mim porque representa uma mudança de postura no projeto.

Em vez de tentar “fechar” toda a arquitetura antes de possuir evidências, quero utilizar protótipos para reduzir incertezas.

---

# 18. Uso de inteligência artificial

Ferramentas de inteligência artificial fazem parte do processo de desenvolvimento do Armazena.

Elas são utilizadas como apoio em atividades como:

- análise de alternativas;
- arquitetura;
- revisão;
- documentação;
- investigação;
- geração assistida de código;
- planejamento de testes.

Meu objetivo, porém, não é delegar a responsabilidade técnica à IA.

O fluxo que pretendo manter é:

1. compreender o requisito;
2. estudar a decisão;
3. comparar alternativas;
4. planejar;
5. utilizar IA como apoio à implementação;
6. revisar o código;
7. entender as alterações;
8. testar;
9. corrigir;
10. integrar somente após validação.

Código gerado por IA não será considerado correto automaticamente.

Da mesma forma, uma recomendação arquitetural fornecida por IA não será adotada apenas por ter sido sugerida.

Quero utilizar essas ferramentas como aceleradores de aprendizado e desenvolvimento, e não como substitutas do meu entendimento.

---

# 19. Minha participação no processo

Uma das metas do Armazena é que o projeto represente minha evolução como desenvolvedor.

Por isso, não quero que meu portfólio mostre apenas o resultado final.

Quero registrar também o processo de decisão.

Durante esta fase, participei diretamente da discussão sobre:

- estilo arquitetural;
- stack de backend;
- banco de dados;
- estratégia de frontend;
- operação local;
- infraestrutura;
- containers;
- acesso remoto;
- backup;
- segurança;
- testes;
- papel de ferramentas de IA.

Em vez de simplesmente perguntar qual tecnologia deveria utilizar e aceitar a resposta, procurei analisar as justificativas e questionar pontos em aberto.

Também mantive decisões provisórias quando ainda não existia evidência suficiente.

Considero isso importante porque engenharia de software não consiste apenas em escolher ferramentas.

Também envolve saber:

- quando decidir;
- quando testar;
- quando adiar;
- quando simplificar;
- quando uma solução ainda não possui justificativa.

---

# 20. Direção tecnológica atual

A direção inicial do Armazena pode ser resumida como:

**Python + Django + PostgreSQL**, organizados em um **monólito modular**, com interface inicialmente baseada em **Django Templates, Bootstrap e JavaScript**, executados sobre uma infraestrutura local baseada em Linux.

Containers permanecem como uma alternativa forte para padronizar desenvolvimento e implantação, mas o uso definitivo em produção ainda precisa ser validado.

O acesso remoto deverá evitar exposição direta do ambiente local.

Serviços cloud serão complementares, sem constituir dependência das operações essenciais.

Segurança, testes, backup e documentação são tratados como partes da arquitetura desde o início.

---

# 21. Estado atual

Este documento representa uma fase de planejamento e decisão arquitetural.

Neste estágio:

- a direção tecnológica foi definida;
- algumas decisões permanecem provisórias;
- protótipos ainda precisam ser executados;
- testes de concorrência ainda precisam ser realizados;
- backup ainda precisa ser validado por restauração;
- infraestrutura de produção ainda não foi consolidada;
- decisões poderão mudar conforme novas evidências surgirem.

Essa distinção é intencional.

Meu objetivo é que a documentação reflita o projeto como ele realmente está, sem apresentar planejamento como implementação ou hipótese como resultado.

---

# Conclusão

A principal conclusão desta fase não foi simplesmente descobrir quais tecnologias utilizar.

Foi aprender que uma stack é consequência das necessidades e restrições do sistema.

Para o Armazena, uma solução relativamente simples, integrada e bem organizada parece atualmente mais adequada do que uma arquitetura distribuída e composta por muitas tecnologias.

Por isso, a direção inicial privilegia:

- simplicidade;
- clareza;
- integridade;
- operação local;
- segurança;
- capacidade de teste;
- manutenção;
- evolução progressiva.

Também decidi preservar deliberadamente algumas incertezas.

Em vez de escolher tudo antecipadamente, pontos como containers em produção, HTMX, acesso remoto, topologia física e estratégias específicas de infraestrutura serão avaliados através de protótipos.

Esse processo faz parte do aprendizado que quero demonstrar com o Armazena: não apenas a capacidade de implementar um sistema, mas também de **pensar, justificar, testar e revisar decisões de engenharia**.