# Evolução do projeto — Organização, requisitos e decisões tecnológicas

**Período:** 09/12/2026 a 18/12/2026

**Projeto:** Armazena — Sistema Integrado de Gestão Comercial

**Fase:** Organização de engenharia, preparação de requisitos e definição tecnológica inicial.

## Contexto

Após a criação da estrutura inicial do Armazena,
o trabalho passou da organização básica dos
repositórios para uma etapa mais estruturada
de engenharia de software.

Durante este período, procurei evitar iniciar
a implementação diretamente.

A prioridade foi estabelecer uma base que permitisse
desenvolver o sistema de forma organizada,
rastreável e tecnicamente justificável.

O trabalho envolveu principalmente:

- organização da gestão do projeto;
- documentação;
- preparação da engenharia de requisitos;
- análise arquitetural;
- avaliação de tecnologias;
- definição de princípios de segurança;
- planejamento de testes;
- preparação do fluxo de desenvolvimento assistido por IA.

Nenhuma funcionalidade comercial é apresentada
neste registro como implementada.

---

# 1. Consolidação da fundação documental

A primeira etapa foi concluir a estrutura documental
iniciada no primeiro dia.

Foram organizados documentos e modelos destinados
a registrar diferentes partes do desenvolvimento,
incluindo:

- requisitos;
- regras de negócio;
- decisões arquiteturais;
- reuniões;
- testes;
- feedback;
- solicitações de mudança;
- registros de desenvolvimento.

Essa estrutura foi planejada para permitir
rastreabilidade sem transformar o projeto
em um processo burocrático excessivo.

A intenção é produzir documentação quando ela
ajuda a compreender, manter ou justificar
o sistema.

---

# 2. Confidencialidade e separação entre conteúdo público e privado

Um dos pontos trabalhados foi a definição
mais clara sobre quais informações podem
ou não aparecer no portfólio.

O projeto utiliza dois contextos de documentação:

- um repositório privado, destinado ao desenvolvimento
  completo e à documentação interna;
- um repositório público, destinado à apresentação
  profissional do processo de engenharia e aprendizado.

Foi estabelecida uma classificação conceitual
das informações entre conteúdos públicos,
internos, confidenciais e sensíveis.

Essa divisão passou a orientar as publicações.

Entre os cuidados adotados estão:

- não publicar credenciais;
- não publicar dados reais de clientes;
- não publicar informações comerciais sensíveis;
- não publicar detalhes de infraestrutura que possam gerar risco;
- utilizar dados fictícios em futuras demonstrações;
- revisar conteúdos antes de enviá-los ao repositório público.

Essa etapa me ajudou a perceber que documentação
de portfólio também precisa considerar segurança
e responsabilidade profissional.

---

# 3. Organização da gestão do projeto no GitHub

O gerenciamento do desenvolvimento também foi
estruturado dentro do GitHub.

Passei a trabalhar com elementos como:

- issues;
- labels;
- milestones;
- branches;
- pull requests;
- revisão antes do merge;
- acompanhamento do estado das tarefas.

A ideia é que uma atividade relevante possa seguir
um fluxo semelhante a:

1. identificar uma necessidade;
2. registrar ou selecionar uma issue;
3. iniciar o trabalho;
4. criar uma branch;
5. desenvolver ou documentar a alteração;
6. revisar;
7. abrir um pull request;
8. validar;
9. realizar o merge;
10. registrar a conclusão.

Essa organização representa uma evolução importante
em relação a simplesmente alterar arquivos
diretamente na branch principal.

---

# 4. Conclusão da fundação inicial do projeto

A fase inicial de organização documental foi
considerada concluída após a criação e revisão
dos principais elementos necessários para
iniciar as próximas etapas.

Entre os resultados dessa fundação estão:

- repositórios separados;
- políticas iniciais de publicação;
- documentação de abertura do projeto;
- metodologia de desenvolvimento;
- templates de documentação;
- development log;
- fluxo de branches e pull requests;
- organização das atividades no GitHub.

Essa conclusão representa apenas a fundação
do processo de desenvolvimento.

Ela não representa conclusão do sistema.

---

# 5. Início da engenharia de requisitos

Após organizar a base do projeto,
a próxima fase passou a ser a engenharia
de requisitos.

O objetivo é compreender detalhadamente
como as operações deverão funcionar antes
de transformá-las em código.

Foram priorizadas inicialmente as áreas
mais importantes para o funcionamento
do estabelecimento:

- estoque;
- vendas;
- fiado.

A proposta aprovada funciona como referência inicial,
mas não é considerada uma especificação técnica
completa.

Ainda será necessário levantar e validar
regras operacionais específicas.

Esse cuidado evita transformar suposições
do desenvolvedor em regras de negócio inexistentes.

---

# 6. Avaliação tecnológica

Uma das atividades mais importantes deste período
foi analisar as tecnologias que poderão formar
a primeira versão do Armazena.

Em vez de simplesmente escolher uma stack conhecida,
procurei avaliar as tecnologias considerando
as características reais do projeto.

Entre os critérios utilizados estiveram:

- simplicidade;
- manutenção por uma equipe pequena;
- integridade dos dados;
- operação local;
- segurança;
- facilidade de testes;
- curva de aprendizado;
- possibilidade de evolução;
- complexidade operacional.

As discussões resultaram em uma direção tecnológica
inicial, mas nem todas as decisões foram tratadas
como definitivas.

---

# 7. Arquitetura: monólito modular

A direção arquitetural inicial escolhida
foi um monólito modular.

A decisão foi baseada principalmente na forte
integração existente entre áreas como:

- vendas;
- estoque;
- caixa;
- fiado;
- financeiro.

Uma arquitetura distribuída adicionaria
complexidade operacional que ainda não possui
justificativa no estágio atual.

Ao mesmo tempo, foi identificado que um monólito
mal organizado também pode se tornar difícil
de manter.

Por isso, a direção não é apenas construir
um “monólito”, mas organizar responsabilidades
e reduzir acoplamentos desnecessários
entre os módulos.

---

# 8. Backend: Python e Django

Python e Django foram selecionados como
direção inicial para o backend.

A escolha foi analisada considerando recursos
que o projeto provavelmente utilizará diretamente,
como:

- ORM;
- migrations;
- autenticação;
- usuários;
- grupos;
- permissões;
- forms;
- templates;
- testes.

A decisão também considera produtividade
e compatibilidade com meus objetivos
de aprendizado.

Durante a análise também foram definidos
alguns cuidados.

O Django Admin não deverá ser considerado
automaticamente a interface do operador de caixa.

Também foi decidido evitar adicionar APIs
antes de existir uma necessidade concreta.

---

# 9. Banco de dados: PostgreSQL

PostgreSQL foi selecionado como direção inicial
para persistência dos dados.

A escolha considera principalmente requisitos
relacionados a:

- transações;
- integridade;
- concorrência;
- restrições;
- aplicações multiusuário.

Um aprendizado importante foi compreender
que escolher um banco robusto não elimina
a necessidade de projetar corretamente
as operações da aplicação.

Fluxos como venda e atualização de estoque
ainda precisarão de modelagem cuidadosa
e testes específicos de concorrência.

---

# 10. Estratégia inicial de frontend

A direção atual evita criar uma aplicação
frontend separada na primeira versão.

Foram selecionados inicialmente:

- Django Templates;
- Bootstrap;
- JavaScript simples.

Essa abordagem reduz a quantidade de componentes
e mantém interface e backend dentro
da mesma aplicação.

HTMX permanece como possibilidade para partes
mais interativas, especialmente o PDV,
mas sua utilização ainda deverá ser avaliada
por meio de protótipo.

React e Vue não foram descartados permanentemente,
mas não possuem justificativa suficiente
no estágio atual.

---

# 11. Operação sem internet

O requisito de manter as operações essenciais
disponíveis mesmo sem conexão externa teve
forte influência sobre a arquitetura.

A direção inicial prevê que o núcleo operacional
permaneça local.

Foi importante distinguir dois conceitos:

**funcionar sem internet não significa funcionar
sem servidor ou sem rede local.**

O objetivo é impedir que serviços externos
se tornem dependências das operações essenciais.

O comportamento real ainda deverá ser demonstrado
através de protótipo e testes.

---

# 12. Infraestrutura e Linux

Ubuntu Server LTS foi selecionado como direção
inicial para o ambiente servidor.

Além da compatibilidade com as tecnologias
avaliadas, a decisão também representa uma
oportunidade de aprendizado profissional
em administração Linux.

Entretanto, ainda existem questões abertas,
como a topologia física definitiva.

Ainda deverá ser avaliado se o ambiente utilizará
um servidor dedicado ou alguma configuração
diferente.

Nenhuma dessas alternativas é tratada
como validada neste momento.

---

# 13. Docker e containers

Docker e Docker Compose foram considerados
como ferramentas para tornar os ambientes
mais reproduzíveis.

Entretanto, a decisão de utilizá-los em produção
não foi tratada como definitiva.

Durante a análise identifiquei que containers
também adicionam responsabilidades relacionadas a:

- volumes;
- redes;
- logs;
- atualizações;
- reinicialização;
- recuperação.

Também ficou registrado um princípio importante:

**persistência de volume não substitui backup.**

A utilização real de Docker na implantação
deverá ser avaliada através de protótipo.

---

# 14. Backup e recuperação

A estratégia conceitual definida considera
três elementos:

1. backup local;
2. cópia externa;
3. testes de restauração.

Ainda não foram definidos parâmetros como:

- frequência;
- retenção;
- RPO;
- RTO;
- criptografia;
- ferramenta definitiva;
- armazenamento externo.

Também não foi executado teste de restauração
nesta etapa.

A principal conclusão foi que uma cópia de dados
não deverá ser considerada um backup confiável
sem a capacidade comprovada de restauração.

---

# 15. Segurança desde o planejamento

Segurança continuou sendo tratada como requisito
transversal do projeto.

Entre os pontos considerados estão:

- autenticação;
- permissões;
- princípio do menor privilégio;
- proteção de credenciais;
- separação de ambientes;
- dados fictícios em desenvolvimento;
- restrição de acesso ao banco;
- HTTPS em produção;
- atualização de dependências;
- auditoria de operações críticas;
- recuperação de dados.

Uma decisão ainda pendente é o modelo definitivo
de usuário.

A possibilidade de utilizar um modelo personalizado
baseado em `AbstractUser` deverá ser avaliada
antes das primeiras migrations relevantes.

---

# 16. Qualidade e testes

Também foi definida uma direção para introduzir
testes desde o início da implementação.

Os tipos de testes previstos incluem:

- regras de negócio;
- integração;
- fluxos críticos;
- concorrência;
- restauração;
- testes manuais.

O Django Test Framework foi mantido como
ferramenta inicial.

Outras ferramentas, como análise estática,
verificação de dependências e integração contínua,
serão avaliadas progressivamente.

Nenhum desses testes é apresentado neste registro
como já executado sobre o sistema comercial.

---

# 17. Tecnologias conscientemente adiadas

Durante a avaliação, também considerei importante
registrar tecnologias que não serão introduzidas
sem uma necessidade concreta.

Entre elas estão, no estágio atual:

- microserviços;
- Kubernetes;
- frontend SPA separado;
- Redis;
- Celery;
- Django REST Framework;
- aplicativo mobile nativo;
- multi-tenancy;
- alta disponibilidade;
- replicação de banco;
- infraestrutura cloud completa.

O objetivo não é rejeitar essas tecnologias,
mas evitar adicionar complexidade antecipadamente.

---

# 18. Uso de inteligência artificial

A estratégia de utilização de IA também
foi refinada durante este período.

O fluxo definido prevê o uso de ferramentas
como apoio, mas não como responsáveis finais
pelas decisões.

A direção atual utiliza:

- Claude Code como apoio principal à implementação;
- ChatGPT/Codex como apoio a planejamento,
  arquitetura, revisão, testes, investigação
  e documentação.

O princípio adotado é que código ou recomendações
geradas por IA não sejam consideradas corretas
automaticamente.

O processo esperado envolve:

1. compreender o requisito;
2. planejar;
3. implementar com apoio de IA;
4. revisar;
5. testar;
6. validar;
7. integrar.

Minha participação permanece necessária
em todas essas etapas.

---

# 19. Minha participação nas decisões

Uma preocupação durante esta fase foi evitar
que ferramentas de inteligência artificial
substituíssem o processo de aprendizado.

As ferramentas foram utilizadas para propor
alternativas, levantar riscos e auxiliar
na organização.

Entretanto, participei diretamente:

- da organização dos repositórios;
- da execução dos comandos Git;
- da criação e revisão das branches;
- dos commits;
- dos pull requests;
- da organização das issues;
- da análise das alternativas tecnológicas;
- da discussão sobre arquitetura;
- da definição do que deveria permanecer provisório;
- da revisão dos documentos antes do merge.

Procurei questionar recomendações,
comparar alternativas e manter decisões abertas
quando ainda não existia evidência suficiente.

Esse processo tem sido tão importante para
meu aprendizado quanto a futura implementação.

---

# 20. Dificuldade com Git durante a documentação tecnológica

Durante a publicação de uma branch relacionada
à documentação das decisões tecnológicas,
o envio ao repositório remoto retornou
temporariamente um erro HTTP 503.

Em vez de recriar o repositório ou utilizar
operações destrutivas, analisei o estado local.

Foram utilizados comandos como:

```bash
git status
git remote -v
git fetch origin
git ls-remote origin
```

Essas verificações mostraram que:

- a branch local estava preservada;
- o diretório de trabalho estava limpo;
- o remote estava correto;
- operações de leitura do repositório remoto
  estavam funcionando.

Posteriormente, o `git push` foi executado
com sucesso.

Essa situação reforçou a importância de diagnosticar
o problema antes de aplicar comandos mais agressivos.

Após o merge, também foi necessário compreender
a diferença entre a referência local da branch
e o estado da branch remota ao realizar sua limpeza.

---

# 21. Documentação das decisões tecnológicas

As discussões arquiteturais foram consolidadas
em documentação técnica.

A versão interna registra detalhes,
riscos, alternativas, pendências e possíveis
ADRs futuros.

Uma versão pública foi preparada separadamente,
com foco em:

- raciocínio de engenharia;
- critérios utilizados;
- trade-offs;
- aprendizado;
- decisões provisórias;
- participação ativa no processo.

Essa separação permite apresentar o projeto
profissionalmente sem expor informações
inadequadas para um repositório público.

---

# 22. Conhecimentos trabalhados

Durante este período, trabalhei conceitos relacionados a:

- engenharia de software;
- requisitos;
- arquitetura;
- monólitos modulares;
- Django;
- PostgreSQL;
- concorrência;
- transações;
- renderização server-side;
- Linux;
- containers;
- redes;
- segurança;
- backup e recuperação;
- testes;
- Git;
- GitHub;
- documentação técnica;
- ADRs;
- análise de trade-offs;
- desenvolvimento assistido por IA.

Nem todos esses conhecimentos representam
tecnologias já implementadas.

Parte deles foi trabalhada durante análise
e planejamento.

---

# 23. Evolução em relação ao primeiro dia

No primeiro registro, a stack tecnológica
ainda estava indefinida e o foco estava
principalmente na organização inicial.

Ao final deste período, o projeto possui
uma direção técnica mais clara.

Foram estabelecidas como direções iniciais:

- monólito modular;
- Python;
- Django;
- PostgreSQL;
- Django Templates;
- Bootstrap;
- JavaScript simples;
- Ubuntu Server LTS;
- núcleo operacional local.

Também foram identificadas diversas decisões
que ainda deverão ser avaliadas experimentalmente,
como:

- HTMX;
- Docker na implantação;
- acesso remoto;
- topologia física;
- backup detalhado;
- comportamento sob concorrência.

Essa distinção entre decisão e hipótese
é uma das principais evoluções desta fase.

---

# 24. Situação atual

O Armazena ainda não possui suas funcionalidades
comerciais apresentadas como implementadas
neste registro.

O projeto encontra-se em transição entre
planejamento, engenharia de requisitos
e preparação arquitetural para a implementação.

As próximas etapas deverão transformar
parte das decisões atuais em protótipos,
testes e código efetivamente validado.

---

# 25. Próximos passos

Entre os próximos trabalhos previstos estão:

- continuar o levantamento de requisitos;
- detalhar regras de estoque, vendas e fiado;
- definir o modelo de usuário;
- estruturar os limites dos módulos;
- modelar estoque, lotes e validade;
- definir a matriz de permissões;
- preparar ADRs para decisões relevantes;
- iniciar protótipos para pontos ainda incertos;
- preparar o ambiente inicial de desenvolvimento;
- iniciar a implementação somente após
  as decisões necessárias estarem suficientemente claras.

---

Gabriel Pedrozo Ribeiro

Sistemas de Informação — UFLA.