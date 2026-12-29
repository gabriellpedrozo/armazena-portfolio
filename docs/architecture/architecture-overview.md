# Arquitetura do Armazena

[← Índice da documentação](../README.md)

**Situação em 29/12/2026:** M03 (arquitetura e prototipação) em
andamento. Este documento apresenta a arquitetura **proposta** em
nível conceitual. A fundação técnica existe, mas as
funcionalidades comerciais ainda não foram implementadas e o
sistema não está pronto para produção.

## 1. Visão geral

O Armazena é um sistema de gestão comercial para pequenos
estabelecimentos. A direção escolhida é uma aplicação web em
Django, organizada como **monólito modular**, com PostgreSQL e
interface integrada baseada em Django Templates, Bootstrap e
JavaScript simples. As operações essenciais deverão ficar em um
**núcleo operacional local**, com Linux como direção inicial para
o servidor.

## 2. Princípios arquiteturais

- **Simplicidade:** cada componente novo traz custo de
  configuração, atualização e manutenção.
- **Integridade dos dados:** operações relacionadas devem manter o
  sistema em um estado coerente.
- **Continuidade local:** a internet externa não deverá ser
  condição para as operações essenciais.
- **Segurança desde a fundação:** controles acompanham o
  desenvolvimento, em vez de ficarem para o final.
- **Decisão com evidência:** o que ainda não foi testado permanece
  em aberto.

### Por que um monólito modular

Vendas, estoque, caixa e fiados compartilham dados e regras. Uma
única aplicação com um banco relacional permite tratar essa
integração com transações locais, sem comunicação entre serviços,
autenticação distribuída ou múltiplas implantações. Para um
projeto mantido principalmente por uma pessoa, microsserviços
acrescentariam complexidade sem resolver um problema atual.

Monólito não significa código sem organização: a intenção é
separar responsabilidades por domínio e controlar o acoplamento.

## 3. Arquitetura conceitual

```mermaid
flowchart TB
    USUARIO(["Usuário"]) --> NAVEGADOR["Navegador"]

    subgraph NUCLEO["Núcleo operacional local (proposto)"]
        subgraph APP["Aplicação web Django"]
            INTERFACE["Interface integrada"]
            REGRAS["Regras de negócio (planejadas)"]
            INTERFACE --> REGRAS
        end
        BANCO[("PostgreSQL")]
        REGRAS --> BANCO
    end

    NAVEGADOR --> INTERFACE
    NUCLEO -. "complemento possível" .-> EXTERNOS["Serviços externos (futuros)"]
```

O diagrama mostra responsabilidades, não a topologia física: ele
não define onde cada componente será instalado. Cópias externas,
notificações e monitoramento são exemplos de recursos que
serviços cloud poderão complementar no futuro. Nenhum deles está
implementado.

A separação de responsabilidades pretendida é:

- **interface:** apresentar informações e receber ações do
  usuário;
- **regras de negócio:** validar e coordenar as operações, de
  forma testável;
- **persistência:** armazenar os dados e aplicar restrições de
  integridade.

## 4. Organização modular planejada

```mermaid
flowchart TB
    subgraph MONOLITO["Monólito modular: módulos conceituais"]
        subgraph OPERACAO["Operação comercial"]
            PRODUTOS["Produtos e preços"] ~~~ ESTOQUE["Estoque e validade"]
            ESTOQUE ~~~ VENDAS["Vendas e frente de caixa"]
        end
        subgraph GESTAO["Relacionamento e gestão"]
            CLIENTES["Clientes e fiados"] ~~~ FORNECEDORES["Fornecedores e despesas"]
            FORNECEDORES ~~~ RELATORIOS["Relatórios"]
        end
        subgraph BASE["Base transversal"]
            IDENTIDADE["Identidade e permissões"]
        end
        OPERACAO ~~~ GESTAO
        GESTAO ~~~ BASE
    end
```

Os blocos representam **domínios planejados**, não microsserviços
nem aplicações Django já criadas. O agrupamento serve à leitura e
não estabelece dependências. Em identidade e permissões existe
apenas a base: modelo personalizado de usuário, autenticação
administrativa inicial e estrutura de grupos e permissões. Os
limites internos serão refinados com a modelagem.

## 5. Integridade e consistência dos dados

Uma venda poderá afetar estoque, caixa, histórico e saldo de
fiado. Essas alterações precisam ser confirmadas em conjunto: se
uma etapa falhar, as demais não podem permanecer registradas pela
metade. Por isso, as **transações** do banco são centrais na
proposta.

PostgreSQL e Django fornecem os mecanismos, mas não garantem
sozinhos o resultado. Vendas simultâneas do mesmo produto, por
exemplo, exigirão definir restrições, bloqueios quando
necessários e tratamento de falhas. Esses fluxos ainda não foram
implementados nem testados.

## 6. Operação local e continuidade

O objetivo é manter as operações essenciais disponíveis durante
interrupções da internet, evitando que a interface dependa de
recursos externos para funcionar. Esse comportamento **ainda não
foi validado**.

Funcionar sem internet não é funcionar sem infraestrutura local.
O sistema continuará dependendo de energia, servidor, rede local
e banco de dados. Falhas nesses elementos são riscos próprios,
que pedem planejamento de backup e recuperação.

## 7. Segurança e qualidade

Já fazem parte da fundação:

- hash de senhas pelos mecanismos do Django;
- configurações separadas por ambiente;
- quatro testes automatizados iniciais;
- análise estática com Ruff e auditoria de dependências com
  pip-audit;
- restrições no ambiente Docker de desenvolvimento, descritas no
  [estudo de caso](../security/docker-hardening.md).

Essas medidas são iniciais e não equivalem a uma validação de
segurança para produção.

## 8. Integração contínua

```mermaid
flowchart TB
    CODIGO["Alterações de código"] --> ACTIONS["GitHub Actions"]
    ACTIONS --> VERIFICACOES

    subgraph VERIFICACOES["Verificações de qualidade"]
        RUFF["Ruff: análise e formatação"] ~~~ DJANGO["Verificações do Django"]
        DJANGO ~~~ TESTES["Testes com PostgreSQL"]
        TESTES ~~~ AUDIT["pip-audit: dependências"]
    end

    VERIFICACOES --> RESULTADO(["Resultado das verificações"])
```

Esta representação é lógica e não determina a ordem
de execução dos jobs. O pipeline pertence ao repositório
privado da aplicação. O build da imagem Docker na
integração contínua e a implantação automática não foram
validados no contexto desta documentação.

## 9. Decisões em aberto

| Tema | O que falta |
| --- | --- |
| HTMX | Avaliar em protótipo |
| Infraestrutura de produção e Docker em produção | Definir e validar |
| Acesso remoto | Avaliar uma solução que não exponha diretamente o servidor local |
| Serviços cloud | Definir se e quais serão usados |
| Operação sem internet externa | Testar em cenário controlado |
| Backup e recuperação | Consolidar a estratégia e ampliar os testes de restauração, considerando a validação manual básica já realizada |
| Módulos comerciais | Detalhar limites e responsabilidades |

## 10. Documentos relacionados

- [Decisões tecnológicas e direção arquitetural](../engineering/decisoes-tecnologicas.md)
- [M03 — Fundação Técnica](../engineering/m03-fundacao-tecnica.md)
- [Docker Security Hardening](../security/docker-hardening.md)
- [Visão geral do projeto](../overview/project-overview.md)
