# Docker Security Hardening — Armazena

**Estudo de caso** · Ambiente de desenvolvimento ·
Entrega concluída e integrada em 29/12/2026

[← Índice da documentação](../README.md)

## 1. Resumo executivo

O ambiente Docker de desenvolvimento do Armazena, composto por
uma aplicação Django e um banco PostgreSQL com Docker Compose,
recebeu um conjunto de restrições sobre o que entra na imagem,
o que cada serviço recebe, onde a aplicação é publicada, quais
arquivos ela acessa e com quais privilégios é executada.

Após as mudanças, o desenvolvedor registrou a execução local das
verificações, incluindo testes de regressão. O resultado vale
para o ambiente de desenvolvimento. Não representa uma
infraestrutura de produção validada nem uma certificação de
segurança.

## 2. Contexto e objetivo

Ambientes de desenvolvimento costumam priorizar conveniência:
copiar o projeto inteiro para a imagem, montar todo o diretório
no contêiner e compartilhar as mesmas variáveis entre serviços.
Isso facilita o começo, mas amplia o que pode ser exposto por um
erro ou por um componente comprometido.

A entrega buscou:

- reduzir a superfície de ataque e o acesso desnecessário;
- evitar a inclusão indevida de arquivos sensíveis;
- aplicar o menor privilégio;
- preservar a produtividade no desenvolvimento;
- verificar regressões após as alterações.

## 3. Princípios de segurança aplicados

- **Menor privilégio:** cada processo recebe apenas as
  permissões de que precisa.
- **Negar por padrão:** o que não foi explicitamente permitido
  fica de fora.
- **Exposição mínima:** disponibilizar o serviço além da máquina
  local exige uma decisão explícita.
- **Defesa em camadas:** nenhuma medida é tratada como
  suficiente sozinha.

## 4. Análise conceitual de riscos

A análise considera riscos genéricos de ambientes
conteinerizados. Não é um modelo formal de ameaças, e os
benefícios abaixo são esperados, não medidos.

| Risco genérico | Medida adotada | Benefício esperado |
| --- | --- | --- |
| Arquivo sensível incorporado à imagem | Lista de permissão no contexto de build e exclusões recursivas | Menor chance de distribuir credenciais, backups ou dados privados |
| Serviço com acesso a informações que não utiliza | Variáveis separadas por serviço | Menor alcance em caso de comprometimento |
| Configuração obrigatória ausente | Validação das variáveis obrigatórias | Falha identificada cedo |
| Aplicação acessível a outros dispositivos sem intenção | Publicação restrita ao ambiente local por padrão | Menor exposição na rede |
| Processo alterando ou lendo arquivos desnecessários | Montagens específicas, somente leitura onde aplicável | Menor acesso aos arquivos da máquina de desenvolvimento |
| Processo com privilégios excessivos | Usuário não root, sem capabilities, com `no-new-privileges` | Menor possibilidade de abuso e de escalonamento |

## 5. Medidas implementadas

### Contexto de build e execução

O **contexto de build** é o conjunto de arquivos disponibilizado
ao Docker para construir a imagem. O **sistema de arquivos em
execução** é o que o processo enxerga dentro do contêiner: as
camadas da imagem, a camada gravável própria do contêiner,
quando habilitada, e as montagens e volumes. São controles
diferentes. Um arquivo excluído do build ainda pode ficar
visível se uma montagem o expuser durante a execução.

Por isso, a entrega tratou as duas etapas: o contexto passou a
seguir uma lista de permissão, apenas com o necessário à imagem,
e a montagem ampla do projeto foi substituída por montagens
específicas.

### Exclusão do Git e exclusão do contexto Docker

O `.gitignore` orienta o Git a ignorar arquivos não rastreados:
ele não remove automaticamente arquivos que já estão sendo
versionados. Também não impede que um arquivo seja enviado ao
build, porque o contexto Docker tem regras próprias
(`.dockerignore`). Um arquivo local
pode nunca ter sido commitado e, ainda assim, acabar dentro de
uma imagem.

### Variáveis de ambiente e rede

Cada serviço passou a receber somente as variáveis de que
precisa, com validação das obrigatórias. A aplicação é publicada
apenas no ambiente local por padrão; o uso em rede local exige
configuração explícita. Essa restrição reduz a exposição, mas
não substitui firewall nem controle de acesso.

### Identidade e privilégios

Executar sem root e remover capabilities são medidas
relacionadas, mas distintas:

- O **usuário não root** limita o que o processo pode fazer com
  base na sua identidade e nas permissões de arquivos.
- As **capabilities Linux** dividem os poderes tradicionalmente
  associados ao root em permissões menores. Remover as
  desnecessárias restringe o que o processo pode obter ou
  utilizar, independentemente do nome do usuário.
- A opção **`no-new-privileges`** impede que o processo ganhe
  privilégios ao executar outros programas, por exemplo por meio
  de binários com `setuid`.

Essas restrições foram aplicadas à aplicação. Elas não eliminam
o risco de falhas no próprio código, no kernel ou no Docker.

## 6. Decisões técnicas e trade-offs

| Decisão | Ganho | Custo no desenvolvimento |
| --- | --- | --- |
| Lista de permissão no build | Diretórios e recursos não contemplados permanecem excluídos; arquivos novos em diretórios permitidos podem ser incluídos, conforme as regras aplicáveis | Um recurso novo e necessário precisa ser incluído na lista |
| Montagens específicas | Acesso limitado ao que é usado | Novos diretórios precisam ser declarados |
| Somente leitura onde aplicável | Impede alterações a partir do contêiner | Ferramentas internas não conseguem escrever nessas áreas; a leitura continua permitida |
| Usuário não root | Menos privilégios | Permissões de escrita precisam ser planejadas |
| Variáveis por serviço | Menos compartilhamento | Mais declarações para manter |
| Publicação apenas local | Menos exposição | Testes em outro dispositivo exigem configuração explícita |

As restrições não poderiam inviabilizar o trabalho diário. O
armazenamento de cache das ferramentas de qualidade precisou ser
ajustado, e a escrita foi preservada nos recursos necessários.
Depois disso, foram verificadas a recarga automática, a execução
de testes e migrations e a formatação de um arquivo temporário.

## 7. Validações e resultados

Os resultados abaixo foram registrados pelo desenvolvedor após
execução local em 29/12/2026. **Automatizada** indica
verificação feita por ferramenta ou teste; **manual**, ação ou
conferência direta; **verificação local**, conferência cujo
método detalhado não foi especificado.

| Verificação | Tipo | Resultado registrado |
| --- | --- | --- |
| Construção e conteúdo da imagem | Verificação local | Build concluído; conteúdo esperado presente |
| Padrões sensíveis selecionados | Verificação local | Nenhuma ocorrência na verificação |
| Banco de dados | Verificação local | PostgreSQL saudável; volume persistente preservado |
| Publicação da porta e montagens | Verificação local | Restrição, montagens e permissões verificadas |
| Privilégios da aplicação | Verificação local | Execução sem root, capabilities zeradas e `NoNewPrivs` ativo |
| Fluxo de desenvolvimento | Verificação local | Escrita necessária, cache, formatação temporária e recarga automática funcionando |
| Login administrativo | Manual | Validado |
| Ruff | Automatizada | Aprovado |
| Django system check e modelos | Automatizada | Sem problemas; nenhuma alteração de modelo pendente |
| Testes existentes da aplicação | Automatizada | 4 de 4 aprovados |
| pip-audit | Automatizada | Nenhuma vulnerabilidade conhecida identificada naquela execução |
| Backup | Manual | Backup criado; leitura verificada com `pg_restore` |

Os quatro testes automatizados **não são testes específicos de
segurança Docker**. São testes existentes da aplicação,
utilizados aqui para detectar regressões.

### Persistência não é backup

Um volume persistente mantém os dados quando o contêiner é
recriado, mas não protege contra exclusão, corrupção ou perda do
volume. O backup é uma cópia separada. Conferir que ele pode ser
lido também não equivale a restaurá-lo: **a restauração do
backup desta entrega não foi executada**.

### Auditoria de dependências não é avaliação completa

O `pip-audit` compara as dependências Python com bases de
vulnerabilidades conhecidas. Não analisa o código da aplicação,
a configuração dos contêineres nem falhas ainda não catalogadas,
e o resultado reflete apenas o momento da execução.

## 8. Limitações e trabalhos futuros

| Ainda não validado | Próximo passo |
| --- | --- |
| Implantação em produção | Definir e avaliar a arquitetura de produção |
| Funcionamento em host Linux | Executar validação específica |
| Acesso pela rede local | Testar em cenário controlado |
| Operação sem internet externa | Construir protótipo e testar |
| Build da imagem na integração contínua | Incluir e validar essa etapa |
| Restauração do backup desta entrega | Restaurar em ambiente separado |

## 9. Aprendizados técnicos

- Proteger o build não basta: a execução precisa de controles
  próprios.
- Listas de permissão tornam as inclusões conscientes, mas
  exigem manutenção.
- Usuário não root, capabilities e `no-new-privileges` atuam em
  aspectos diferentes.
- Uma restrição só está pronta depois de verificar que o fluxo
  de trabalho continua funcionando.
- Registrar o que não foi testado faz parte do resultado.

## 10. Participação do desenvolvedor

Gabriel Pedrozo Ribeiro, estudante de Sistemas de Informação na
UFLA, definiu o escopo e as restrições de segurança, revisou e
aprovou o planejamento, revisou as implementações e solicitou
ajustes. Também executou os testes locais, validou manualmente a
aplicação, criou e verificou o backup e decidiu pela integração.

Ferramentas de inteligência artificial auxiliaram na análise,
no planejamento, na implementação, na documentação e na revisão
técnica. Esse apoio não substituiu a execução das validações nem
a decisão de integrar.

## 11. Referências oficiais

- [Docker — Build context](https://docs.docker.com/build/concepts/context/)
- [Docker — Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker — Compose file: services](https://docs.docker.com/reference/compose-file/services/)
- [Docker — Engine security](https://docs.docker.com/engine/security/)
- [Docker — Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [OWASP — Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [PyPA — pip-audit](https://github.com/pypa/pip-audit)

As referências serviram de apoio conceitual. Este estudo não
declara conformidade com a OWASP ou com outros frameworks.
