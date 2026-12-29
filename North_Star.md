# North Star: SRS API

Este é o guia do projeto. Volte aqui quando não souber o que fazer, o que estudar ou se já pode avançar.

**Sumário**

1. [O projeto](#1-o-projeto)
2. [Como trabalhar](#2-como-trabalhar)
3. [Estrutura do projeto](#3-estrutura-do-projeto)
4. [As 10 fases](#4-as-10-fases)
5. [Fontes de estudo](#5-fontes-de-estudo)
6. [Quando travar](#6-quando-travar)

---

## 1. O projeto

### O que é

Uma API REST de **repetição espaçada**. O usuário cria baralhos de cartões (pergunta e resposta), revisa os que vencem no dia e diz o quanto foi fácil lembrar. Um algoritmo usa essa resposta para decidir quando o cartão volta: logo, se a pessoa errou; daqui a semanas, se foi fácil.

### Finalidade

- **Aprender:** construir um backend Java do início ao fim, entendendo cada decisão.
- **Portfólio:** ter um projeto publicado, testado e documentado, que você saiba defender numa entrevista.
- **Uso real:** a API deve servir para estudar de verdade, mesmo sem frontend.

### Escopo

| Dentro | Fora |
|---|---|
| Cadastro e login com JWT | Frontend |
| CRUD de baralhos e cartões | Login social, recuperação de senha por e-mail |
| Revisão com agendamento (SM-2 e FSRS) | Microsserviços, mensageria, Kubernetes |
| Estatísticas de estudo | Otimização para milhões de usuários |
| Importação de CSV/TSV | Imagens e áudio nos cartões |
| Testes, CI, documentação e deploy | Baralhos compartilhados |

Teve uma ideia nova no meio do caminho? Anote como issue para depois da fase 10 e siga em frente.

### Tecnologias

| Tecnologia | Papel | Por que esta |
|---|---|---|
| Java 21 | Linguagem | Versão LTS, já instalada |
| Maven | Dependências e build | Explícito e padronizado |
| Spring Boot | Base da aplicação web | O mais comum no mercado Java |
| PostgreSQL | Banco de dados | Relacional, robusto e gratuito |
| Flyway | Versiona o esquema do banco | O banco evolui junto com o código |
| Spring Data JPA | Liga objetos a tabelas | Padrão do ecossistema |
| Spring Security | Autenticação e autorização | Padrão do ecossistema |
| JUnit e Mockito | Testes unitários | Padrão do ecossistema |
| Testcontainers | Testes com um Postgres real | Testa o que roda em produção |
| Docker | Banco local e empacotamento | Mesmo ambiente em qualquer máquina |
| GitHub Actions | Integração contínua | Você já conhece |

**Sem Lombok no início.** Use `record` nos DTOs e escreva construtores e getters das entidades à mão até entender o que o Lombok esconderia.

---

## 2. Como trabalhar

### O ciclo de cada tarefa

1. **Estude o mínimo** para começar, não o assunto inteiro.
2. **Faça o mini-lab** da fase, fora do projeto.
3. **Feche tudo e implemente** de memória. Travou? Consulte, feche e continue.
4. **Explique** no `DIARIO.md` o que fez, por que e onde travou.

> Se você consegue assistir, mas não refazer sem olhar, ainda não aprendeu.

### Como fazer um mini-lab

1. Leia a pergunta e **anote seu palpite**.
2. Escreva o menor código que a responda (5 a 30 linhas).
3. Rode e compare com o palpite.
4. Mude uma coisa, preveja o resultado e rode de novo.

O limite é de 20 a 30 minutos. Os labs ficam em `~/labs`, fora deste repositório, e podem ser feios. As respostas não estão neste arquivo de propósito.

### Fluxo no Git

Há duas branches permanentes:

- **`main`:** só recebe fases concluídas, sempre por Pull Request vindo da `dev`.
- **`dev`:** reúne as tarefas da fase em andamento.

Cada fase é uma **issue**, e cada tarefa da issue ganha a própria branch:

1. Atualize a `dev` e crie a branch da tarefa a partir dela, como `feat/crud-baralhos`.
2. Faça commits pequenos, cada um com uma mudança que faça sentido sozinha.
3. Leia seu próprio diff, leve a branch para a `dev` e apague-a.
4. Marque a tarefa na issue.
5. Fase concluída? Abra um PR da `dev` para a `main` com `Closes #N` na descrição, para fechar a issue no merge. Use **merge commit**, não squash, para as duas branches não divergirem.

### Política de commits

Formato: `tipo: descrição`, tudo em letras minúsculas.

| Tipo | Quando usar | Exemplo |
|---|---|---|
| `feat` | Funcionalidade nova | `feat: cria endpoint de baralhos` |
| `fix` | Correção de erro | `fix: corrige data da segunda revisão` |
| `test` | Criação ou ajuste de testes | `test: cobre nota inválida no sm-2` |
| `doc` | Documentação | `doc: explica como rodar o projeto` |
| `infra` | Docker, CI e deploy | `infra: adiciona postgres ao compose` |
| `chore` | Manutenção, dependências e refatoração | `chore: atualiza o .gitignore` |

### Registro de decisões

Quando houver mais de um caminho razoável, crie um arquivo curto em `docs/decisoes/` com o **contexto**, as **opções**, a **escolha** e as **consequências**. É um ótimo material para entrevistas. As fases marcam esses pontos com 📝.

### O papel da IA

| Pode | Evite |
|---|---|
| Explicar um conceito ou uma mensagem de erro | Pedir a implementação de uma tarefa |
| Dar uma dica depois de uns 30 minutos travado | Pedir ajuda antes de ler o erro |
| Revisar o código que você escreveu | Colar uma sugestão que você não sabe explicar |
| Fazer perguntas para testar seu entendimento | Deixar que ela decida por você |

---

## 3. Estrutura do projeto

```
srs-api/
├── pom.xml                      # dependências e build (fase 1)
├── compose.yaml                 # Postgres local (fase 1)
├── Dockerfile                   # imagem da aplicação (fase 10)
├── README.md                    # apresentação para quem visita
├── North_Star.md                # este guia
├── DIARIO.md                    # suas anotações
├── .github/workflows/           # CI (fase 7)
├── docs/decisoes/               # registro de decisões
├── http/                        # requisições de exemplo
└── src/
    ├── main/java/dev/danielfbo/srs/
    │   ├── auth/  deck/  card/  review/  scheduler/
    │   ├── stats/  importer/  config/  common/
    ├── main/resources/
    │   ├── application.yaml     # configuração
    │   └── db/migration/        # migrações Flyway
    └── test/java/dev/danielfbo/srs/
```

A organização é por **funcionalidade**: tudo sobre baralhos fica em `deck/`, em vez de espalhado por pastas `controllers/`, `services/` e `repositories/`.

### O que cada parte faz

| Pasta | Responsabilidade | O que estudar | Fase |
|---|---|---|---|
| `scheduler/` | Calcula a próxima data de revisão. Java puro: não conhece Spring, HTTP nem banco | Interfaces, `record`, `enum`, imutabilidade, `java.time`, TDD | 2 e 9 |
| `deck/` | Criar, listar, editar e apagar baralhos | REST, camadas, JPA, DTOs | 3 |
| `card/` | Cartões, sempre dentro de um baralho | Relacionamentos, validação, paginação | 4 |
| `common/` | Tratamento de erros e o que for realmente compartilhado | Exceções, `@RestControllerAdvice` | 4 |
| `review/` | Fila do dia e registro das revisões | Transações, consultas por data, índices | 5 |
| `auth/` | Cadastro, login e emissão de tokens | Hash de senha, JWT | 6 |
| `config/` | Segurança, relógio da aplicação e outros beans | `@Configuration`, `@Bean`, filtros | 5 e 6 |
| `stats/` | Consultas agregadas, só leitura | `GROUP BY`, CTEs, fuso horário | 8 |
| `importer/` | Transforma CSV/TSV em cartões | Upload, streams de I/O, erros por linha | 9 |
| `db/migration/` | Histórico do esquema em SQL | DDL, constraints, Flyway | 3 em diante |
| `http/` | Requisições prontas para testar à mão | HTTP | 1 em diante |

### As camadas dentro de uma funcionalidade

```
requisição → Controller → Service → Repository → banco
                 ↑            ↑
               DTOs       regras de negócio
```

- **Controller:** traduz HTTP. Recebe, valida o formato, chama o service e escolhe o status.
- **Service:** contém as regras e define as transações.
- **Repository:** conversa com o banco.
- **Entidade:** representa uma linha da tabela. Não sai da API.
- **DTO:** formato de entrada ou saída da API.

---

## 4. As 10 fases

| # | Fase | Você aprende principalmente |
|---|---|---|
| 1 | [Fundação](#fase-1-fundação) | Spring Boot, Maven, Docker |
| 2 | [Agendador SM-2](#fase-2-agendador-sm-2) | POO, testes, TDD |
| 3 | [Baralhos](#fase-3-baralhos) | SQL, Flyway, JPA, REST |
| 4 | [Cartões](#fase-4-cartões) | Relacionamentos, validação, erros |
| 5 | [Revisões](#fase-5-revisões) | Transações, tempo, índices |
| 6 | [Autenticação](#fase-6-autenticação) | Spring Security, JWT |
| 7 | [Testes de integração e CI](#fase-7-testes-de-integração-e-ci) | Testcontainers, GitHub Actions |
| 8 | [Estatísticas](#fase-8-estatísticas) | SQL agregado |
| 9 | [Importação e FSRS](#fase-9-importação-e-fsrs) | Arquivos, polimorfismo na prática |
| 10 | [Entrega](#fase-10-entrega) | OpenAPI, Docker, deploy |

### Pronto em qualquer fase

- [ ] A aplicação sobe do zero e os testes passam.
- [ ] As regras novas têm testes.
- [ ] As requisições novas estão em `http/`.
- [ ] O `DIARIO.md` foi atualizado.
- [ ] Você responde às perguntas finais **sem consultar nada**.

---

### Fase 1: Fundação

**Objetivo:** ter uma aplicação Spring Boot no ar, respondendo a uma requisição e conectada a um Postgres no Docker.

**O que estudar**

- Maven: o que são `pom.xml`, dependência, escopo e as fases `compile`, `test` e `package` → *Getting Started* do Maven
- Spring: contêiner, bean e injeção de dependência → *Spring Start Here*, primeiros capítulos
- HTTP: métodos, status, cabeçalhos e corpo → MDN
- Docker: imagem, contêiner, porta e volume → *Get started* do Docker

**Mini-labs**

1. Dois `record` com os mesmos valores são iguais com `equals`? E dois objetos de classes comuns? (`jshell`)
2. Crio uma tabela num Postgres em contêiner, apago o contêiner e subo outro. A tabela continua lá? E usando um volume? (terminal)
3. Se duas classes recebem o mesmo bean, elas recebem o mesmo objeto? (projeto Spring de rascunho)

**Tarefas**

- [ ] Gerar o projeto no Spring Initializr: Maven, Java 21, pacote `dev.danielfbo.srs`, versão estável do Spring Boot. Comece só com Spring Web, Spring Data JPA, PostgreSQL Driver e Validation.
- [ ] Trazer os arquivos para este repositório **sem sobrescrever** `README.md` e `.gitignore`. Una os dois `.gitignore`.
- [ ] Ler o `pom.xml` inteiro e anotar no diário para que serve cada dependência.
- [ ] Criar o `compose.yaml` com Postgres, volume e porta **5433** no host. A 5432 já é usada pelo Postgres local.
- [ ] Configurar a conexão no `application.yaml`, lendo a senha de variável de ambiente.
- [ ] Criar `GET /ping`, que devolve um JSON simples.
- [ ] Registrar a primeira requisição em `http/`.
- [ ] Escrever no README como rodar o projeto.

**Pronto quando**

- [ ] `docker compose up -d` seguido de `./mvnw spring-boot:run` deixa tudo no ar.
- [ ] Nenhuma senha real está no Git.

**Cuidado:** muitos tutoriais usam versões antigas do Spring Boot. Confira a versão antes de copiar uma configuração.

**Responda sem consultar**

1. O que acontece entre a chegada do `GET /ping` e a saída do JSON?
2. O que é injeção de dependência e que problema ela resolve?
3. Qual a diferença entre imagem e contêiner?

---

### Fase 2: Agendador SM-2

**Objetivo:** implementar o algoritmo em Java puro, guiado por testes. É a parte mais interessante do projeto e não depende de Spring nem de banco.

**O que estudar**

- Interfaces, `record`, `enum` e imutabilidade → dev.java
- `java.time`: `Instant`, `LocalDate`, `Duration` → dev.java
- JUnit: `@Test`, asserções e testes parametrizados → guia do JUnit
- TDD: vermelho, verde, refatorar → Martin Fowler
- O algoritmo SM-2 → descrição original no site do SuperMemo

**Mini-labs**

1. `0.1 + 0.2 == 0.3` é verdadeiro em Java? O que isso muda num teste com `double`? (`jshell`)
2. Consigo trocar a implementação de uma interface sem mexer em quem a usa? (um arquivo `.java`)
3. Somar 1 dia a um `LocalDate` de 31 de janeiro dá o quê? E somar 1 mês? (`jshell`)

**Tarefas**

- [ ] Simular o SM-2 **no papel**, com um cartão e cinco revisões. Esses números viram seus primeiros testes.
- [ ] 📝 Decidir a escala de notas da API. O SM-2 usa 0 a 5; aplicativos modernos costumam usar quatro botões (errei, difícil, bom, fácil), como o FSRS da fase 9.
- [ ] Modelar o estado de agendamento do cartão e o resultado de uma revisão como tipos imutáveis.
- [ ] Definir a interface `Scheduler`: recebe o estado atual, a nota e o momento da revisão; devolve o novo estado.
- [ ] Implementar o SM-2 com TDD, um comportamento por vez.
- [ ] Cobrir as bordas: primeira e segunda revisão, erro depois de muitos acertos, fator no limite mínimo, nota inválida.

**Pronto quando**

- [ ] Nada em `scheduler/` importa Spring, JPA ou HTTP.
- [ ] O agendador não chama `Instant.now()`: o momento chega por parâmetro.
- [ ] Os testes rodam em poucos segundos, sem subir a aplicação.

**Sobre métricas de teste:** teste regras e casos de borda, não getters. Use a cobertura para **descobrir o que ficou sem teste**, não como meta. Um bom exame é inverter uma condição no código: se nenhum teste falhar, falta teste.

**Responda sem consultar**

1. Por que o agendador recebe a data em vez de perguntá-la ao sistema?
2. O que você ganha com um estado imutável?
3. Que erro o TDD pegou que você teria deixado passar?

---

### Fase 3: Baralhos

**Objetivo:** fazer o primeiro CRUD completo, da tabela ao endpoint.

**O que estudar**

- SQL: `CREATE TABLE`, tipos, constraints, `INSERT`, `SELECT`, `UPDATE`, `DELETE` → PostgreSQL Tutorial e PGExercises (seção básica)
- Flyway: nomes de arquivos, ordem e checksum → documentação do Flyway
- JPA: entidade, `@Id`, repositório → guia *Accessing Data with JPA*
- REST: recursos, verbos e status → guia *Building a RESTful Web Service*

**Mini-labs**

1. Uma coluna `UNIQUE` aceita dois `NULL`? (`psql`)
2. O que o Flyway faz se eu editar uma migração já aplicada? (projeto de rascunho)
3. Busco uma entidade dentro de uma transação e mudo um campo, sem chamar `save`. O banco muda? (projeto de rascunho, com o log de SQL ligado)

**Tarefas**

- [ ] Escrever à mão, no `psql`, a tabela de baralhos e as cinco operações em SQL. **Só depois** passe para o JPA.
- [ ] 📝 Escolher o tipo de ID: numérico sequencial ou UUID.
- [ ] Adicionar o Flyway pelo starter do Spring Boot e criar a primeira migração.
- [ ] Configurar o Hibernate para **validar** o esquema, nunca criá-lo.
- [ ] Criar entidade, repositório, service, controller e DTOs.
- [ ] Implementar os endpoints:

| Método e rota | Faz | Sucesso |
|---|---|---|
| `POST /decks` | Cria | 201 e cabeçalho `Location` |
| `GET /decks` | Lista | 200 |
| `GET /decks/{id}` | Busca um | 200 |
| `PUT /decks/{id}` | Atualiza | 200 |
| `DELETE /decks/{id}` | Apaga | 204 |

- [ ] Devolver 404 para baralho inexistente.
- [ ] Testar as regras do service com JUnit e Mockito.

**Pronto quando**

- [ ] Apagar o volume do Postgres e subir de novo recria o esquema sozinho.
- [ ] Nenhum controller recebe ou devolve uma entidade.
- [ ] Você leu no log o SQL gerado em cada operação.

**Responda sem consultar**

1. Por que não devolver a entidade direto na resposta?
2. Por que nunca editar uma migração já aplicada?
3. O que cada camada sabe que as outras não deveriam saber?

---

### Fase 4: Cartões

**Objetivo:** relacionar tabelas, rejeitar dados inválidos com clareza e lidar com listas grandes.

**O que estudar**

- SQL: chave estrangeira, `JOIN`, `LIMIT` e `OFFSET` → PGExercises (seção de joins)
- JPA: `@ManyToOne`, carregamento *lazy* e o problema N+1 → documentação do Hibernate
- Bean Validation: `@NotBlank`, `@Size`, `@Valid` → guia *Validating Form Input*
- Erros: `@RestControllerAdvice` e `ProblemDetail` → documentação do Spring e RFC 9457

**Mini-labs**

1. O que acontece se eu apagar um baralho que tem cartões? E com `ON DELETE CASCADE`? (`psql`)
2. Listo 10 cartões e imprimo o nome do baralho de cada um. Quantas consultas aparecem no log? (projeto de rascunho, com baralhos diferentes)
3. Se eu esquecer o `@Valid`, o `@NotBlank` do DTO funciona? (projeto de rascunho)

**Tarefas**

- [ ] Criar a migração de cartões, com chave estrangeira e `NOT NULL` onde fizer sentido.
- [ ] 📝 Decidir o que acontece com os cartões quando o baralho é apagado.
- [ ] Implementar `POST` e `GET` em `/decks/{deckId}/cards`, e `GET`, `PUT` e `DELETE` em `/cards/{id}`.
- [ ] Validar as entradas de baralhos e cartões.
- [ ] Centralizar os erros em `common/`, sempre no mesmo formato, dizendo qual campo falhou.
- [ ] Paginar as listagens, com tamanho máximo de página.
- [ ] Permitir busca de cartões por texto.
- [ ] Testar os controllers com `@WebMvcTest`: caminho feliz, 400 e 404.

**Pronto quando**

- [ ] Nenhuma entrada inválida causa erro 500.
- [ ] Nenhuma resposta de erro mostra stack trace ou SQL.
- [ ] Listar cartões não gera N+1.

**Responda sem consultar**

1. O que é o problema N+1 e como você o percebe?
2. Se a API já valida, por que o banco também precisa de constraints?
3. Quando usar 400, 404 e 409?

---

### Fase 5: Revisões

**Objetivo:** juntar tudo. Ao final desta fase, já dá para estudar de verdade pela API.

**O que estudar**

- Transações: atomicidade, commit e rollback → PostgreSQL Tutorial
- `@Transactional`: onde colocar e quais exceções causam rollback → documentação do Spring
- Índices e `EXPLAIN ANALYZE` → *Use The Index, Luke*
- `Clock` como dependência → documentação do `java.time`

**Mini-labs**

1. Dou `BEGIN`, insiro uma linha e abro outro terminal. A linha aparece lá? E depois do `COMMIT`? (dois `psql`)
2. Um método `@Transactional` salva algo e depois lança uma exceção. O registro fica? E se a exceção for *checked*? (projeto de rascunho)
3. Com 100 mil linhas, o que muda no `EXPLAIN ANALYZE` antes e depois de criar um índice? (`psql`, com `generate_series`)

**Tarefas**

- [ ] 📝 Decidir onde guardar o estado de agendamento: nas colunas do cartão ou em tabela própria. Pense que a fase 9 trará um algoritmo com outros campos.
- [ ] Criar a migração do estado e a do **histórico de revisões**. O histórico só recebe inserções e alimentará as fases 8 e 9.
- [ ] Criar um bean `Clock` em `config/` e usá-lo no service.
- [ ] Implementar `GET /decks/{deckId}/reviews/due`, com os cartões vencidos e um limite.
- [ ] Implementar `POST /cards/{id}/reviews`: recebe a nota, chama o `Scheduler`, atualiza o estado e grava o histórico **na mesma transação**.
- [ ] 📝 Decidir quantos cartões novos entram por dia.
- [ ] Criar o índice da consulta de vencidos e registrar o `EXPLAIN` antes e depois.
- [ ] Testar o service com um `Clock` fixo.

**Pronto quando**

- [ ] Uma falha no meio da revisão não deixa nada pela metade.
- [ ] Você criou um baralho, revisou cartões e viu as datas mudarem como previsto.
- [ ] `scheduler/` continua sem conhecer banco ou Spring.

**Responda sem consultar**

1. O que poderia dar errado sem a transação?
2. Por que guardar o histórico, se o cartão já tem o estado atual?
3. Qual é o custo de criar um índice?

---

### Fase 6: Autenticação

**Objetivo:** dar contas aos usuários e garantir que cada um só acesse o que é seu. É a fase em que mais se trava, então vá devagar.

**O que estudar**

- Autenticação e autorização: a diferença entre as duas → documentação do Spring Security (*Architecture*)
- Hash de senha, salt e BCrypt → OWASP *Password Storage Cheat Sheet*
- JWT: cabeçalho, conteúdo, assinatura e expiração → jwt.io
- Cadeia de filtros do Spring Security e suporte a *resource server* com JWT → documentação do Spring Security

**Mini-labs**

1. O BCrypt da mesma senha, gerado duas vezes, dá o mesmo resultado? Então como o login funciona? (projeto de rascunho)
2. Consigo ler o conteúdo de um JWT sem a chave? E alterá-lo sem ser percebido? (terminal, decodificando Base64)
3. Só adiciono o Spring Security, sem configurar nada. O que acontece com `GET /ping`? (projeto de rascunho)
4. Como adiciono uma coluna `NOT NULL` a uma tabela que já tem linhas? (`psql`)

**Tarefas**

- [ ] Desenhar no papel o caminho de uma requisição: filtro → token → usuário → controller.
- [ ] Criar a migração de usuários, com e-mail único.
- [ ] Implementar `POST /auth/register` e `POST /auth/login`, que devolve um token com validade.
- [ ] Proteger todas as rotas, menos cadastro, login e `/ping`.
- [ ] Preferir o suporte a JWT do próprio Spring Security em vez de escrever um filtro à mão.
- [ ] Criar a migração que dá um dono a cada baralho, tratando os que já existem.
- [ ] Filtrar **todas** as consultas pelo usuário autenticado, inclusive cartões e revisões.
- [ ] 📝 Decidir entre 403 e 404 quando alguém pede um baralho alheio.
- [ ] Ler a chave de assinatura de variável de ambiente.

**Pronto quando**

- [ ] Com dois usuários, um não lê, altera nem apaga nada do outro, e há testes provando isso.
- [ ] Senhas não aparecem em respostas, logs ou no banco em texto puro.
- [ ] Sem token, ou com token expirado ou alterado, a resposta é 401.
- [ ] Login com e-mail inexistente e com senha errada dão a mesma resposta.

**Responda sem consultar**

1. Por que hash, e não criptografia, para senhas?
2. O que impede alguém de trocar o ID do usuário dentro do token?
3. Qual é a desvantagem de um JWT quando você quer encerrar uma sessão?

---

### Fase 7: Testes de integração e CI

**Objetivo:** confiar no projeto inteiro, com testes que usam um Postgres real e rodam a cada push.

**O que estudar**

- Pirâmide de testes: unitário, de fatia e de integração → Martin Fowler
- Testcontainers com Spring Boot e `@ServiceConnection` → documentação do Testcontainers e do Spring Boot
- `@SpringBootTest`, `@DataJpaTest` e `@WebMvcTest`: o que cada um carrega → documentação do Spring Boot
- GitHub Actions com Java e cache do Maven → GitHub Docs

**Mini-labs**

1. Quanto tempo leva o mesmo teste com e sem o contexto do Spring? (projeto de rascunho)
2. Dois testes gravam no mesmo banco. O segundo enxerga os dados do primeiro? E com `@Transactional` no teste? (projeto de rascunho)
3. Um mock de repositório percebe um erro no SQL da consulta? (projeto de rascunho)

**Tarefas**

- [ ] Configurar o Testcontainers com a mesma versão do Postgres do `compose.yaml`.
- [ ] Testar os repositórios que têm consultas escritas por você.
- [ ] Testar de ponta a ponta: cadastro → login → baralho → cartão → revisão → próxima data.
- [ ] Reunir os testes de isolamento entre usuários.
- [ ] Criar o workflow que compila e testa a cada push e PR.
- [ ] Gerar o relatório de cobertura com JaCoCo e investigar o que ficou de fora.
- [ ] Exigir o CI verde para fazer merge na `main` e colocar o badge no README.

**Pronto quando**

- [ ] `./mvnw verify` passa numa máquina que só tem Java e Docker.
- [ ] Os testes passam em qualquer ordem.
- [ ] Um PR com teste quebrado não pode ser mesclado.

**Cuidado:** versões antigas do Testcontainers podem não se conectar a versões recentes do Docker. Se der erro de versão da API, confira isso primeiro.

**Responda sem consultar**

1. Por que não usar um banco em memória, como o H2, nos testes?
2. Quando um mock ajuda e quando ele engana?
3. Por que ter muitos testes unitários e poucos de ponta a ponta?

---

### Fase 8: Estatísticas

**Objetivo:** responder a perguntas sobre os estudos usando SQL de verdade.

**O que estudar**

- `GROUP BY`, `HAVING` e funções de agregação → PGExercises (seção de agregação)
- CTEs, `FILTER` e funções de janela → PostgreSQL Tutorial
- `timestamptz` e `AT TIME ZONE` → documentação do PostgreSQL
- Consultas nativas e projeções → documentação do Spring Data JPA

**Mini-labs**

1. `COUNT(*)` e `COUNT(coluna)` sempre dão o mesmo resultado? (`psql`)
2. Uma revisão feita às 22h em São Paulo cai em que dia se eu agrupar em UTC? (`psql`)
3. Agrupo revisões por dia. Os dias sem revisão aparecem com zero? Como fazê-los aparecer? (`psql`)

**Tarefas**

- [ ] Escrever cada consulta **primeiro no `psql`**, com dados que você consiga conferir à mão.
- [ ] Revisões por dia, num período.
- [ ] 📝 Taxa de retenção: definir o que conta como acerto e quais revisões entram.
- [ ] Carga prevista: cartões que vencem em cada um dos próximos dias.
- [ ] Sequência de dias estudados (*streak*).
- [ ] Permitir que o usuário informe o fuso horário.
- [ ] Gerar uma massa de dados e analisar as consultas com `EXPLAIN ANALYZE`.
- [ ] Testar as consultas com Testcontainers.

**Pronto quando**

- [ ] O agrupamento é feito no banco, não carregando tudo para o Java.
- [ ] Um usuário sem revisões recebe uma resposta coerente, sem divisão por zero.
- [ ] Um teste cobre uma revisão feita perto da meia-noite.

**Responda sem consultar**

1. Qual a diferença entre `WHERE` e `HAVING`?
2. Por que não buscar tudo e somar em Java?
3. Quando vale a pena sair do JPA e escrever SQL nativo?

---

### Fase 9: Importação e FSRS

**Objetivo:** receber dados do mundo real e provar que o desenho da fase 2 aguenta um segundo algoritmo. Se preferir, divida em dois PRs.

**O que estudar**

- `InputStream`, `Reader`, charset e `try-with-resources` → dev.java
- Upload com `MultipartFile` → guia *Uploading Files*
- CSV: aspas, separadores e quebras de linha dentro do campo → RFC 4180
- FSRS: estabilidade, dificuldade e probabilidade de lembrar → wiki do *open-spaced-repetition*
- Padrão *Strategy* → Refactoring Guru

**Mini-labs**

1. `split(",")` funciona com a linha `"Olá, mundo",resposta`? (`jshell`)
2. O que acontece com "ação" se eu gravar em UTF-8 e ler em ISO-8859-1? (`jshell`)
3. O Spring encontra duas implementações da mesma interface. O que acontece ao injetá-la? (projeto de rascunho)

**Tarefas: importação**

- [ ] Implementar `POST /decks/{deckId}/import`, aceitando CSV e TSV.
- [ ] Usar uma biblioteca de CSV em vez de `split`.
- [ ] 📝 Decidir entre importar as linhas válidas ou recusar tudo se houver erro.
- [ ] Informar quantos cartões entraram e quais linhas falharam, com o motivo.
- [ ] Limitar o tamanho do arquivo e tratar cartões repetidos.

**Tarefas: FSRS**

- [ ] Escolher uma versão do FSRS e registrar qual é. Use os parâmetros padrão, sem otimizador.
- [ ] Implementar o FSRS atrás da interface `Scheduler`.
- [ ] Conferir seus resultados com os de uma implementação de referência.
- [ ] Permitir escolher o algoritmo por baralho.
- [ ] 📝 Decidir o que acontece ao trocar o algoritmo de um baralho já em uso. O histórico de revisões ajuda aqui.

**Pronto quando**

- [ ] Arquivo vazio, enorme, com acentos ou com linhas quebradas nunca causa erro 500.
- [ ] O service de revisão não tem um `if` para cada algoritmo.
- [ ] Os testes do SM-2 continuam passando.

**Responda sem consultar**

1. Seu desenho da fase 2 aguentou o FSRS? O que precisou mudar?
2. Que problema o padrão *Strategy* resolve aqui?
3. Por que não carregar o arquivo inteiro na memória?

---

### Fase 10: Entrega

**Objetivo:** deixar o projeto publicado, documentado e pronto para mostrar.

**O que estudar**

- OpenAPI e Swagger UI → springdoc
- Dockerfile *multi-stage*, camadas e usuário sem privilégios → Docker Docs
- Perfis e configuração externa → documentação do Spring Boot
- Logs, níveis e Actuator → documentação do Spring Boot

**Mini-labs**

1. Quanto muda o tamanho da imagem entre um build simples e um *multi-stage*? (terminal)
2. Mudo uma linha de código e refaço a imagem. As dependências são baixadas de novo? Como evitar? (terminal)
3. Dentro de um contêiner, `localhost` aponta para onde? (terminal)

**Tarefas**

- [ ] Documentar a API com OpenAPI, incluindo exemplos, erros e autenticação.
- [ ] Criar o Dockerfile *multi-stage*, com usuário sem privilégios.
- [ ] Fazer o Compose subir aplicação e banco juntos.
- [ ] Separar as configurações de desenvolvimento e produção.
- [ ] Registrar eventos importantes em log, sem dados sensíveis.
- [ ] Expor só o *health check* do Actuator.
- [ ] 📝 Escolher a hospedagem, comparando custo, limites e Postgres disponível **na época**.
- [ ] Fazer o deploy com HTTPS e variáveis de ambiente.
- [ ] Criar um usuário de demonstração com dados de exemplo.
- [ ] Reescrever o README: o que é, link, como rodar, arquitetura, decisões e o que faria diferente.

**Pronto quando**

- [ ] Alguém que nunca viu o projeto consegue usá-lo só com o README.
- [ ] O link público funciona e o Swagger permite testar os endpoints.
- [ ] Você explica o projeto em cinco minutos, sem abrir o código.

**Responda sem consultar**

1. O que acontece, do `git push` até a versão nova estar no ar?
2. Onde ficam os segredos em produção?
3. Se a API ficasse lenta, onde você olharia primeiro?

---

## 5. Fontes de estudo

### Qual usar e quando

| Fonte | Para quê | Quando |
|---|---|---|
| Vídeo curto | Ter a primeira intuição | Antes, no máximo 1 ou 2 |
| Guia ou documentação oficial | Fonte principal | Durante, só a seção necessária |
| Livro | Aprofundar o porquê | Depois de esbarrar no problema |
| Repositórios alheios | Comparar soluções | Depois de fazer a sua |

### Links

**Java e build**
- Java: <https://dev.java/learn/>
- Maven: <https://maven.apache.org/guides/getting-started/>

**Spring**
- Initializr: <https://start.spring.io>
- Guias: <https://spring.io/guides>
- Spring Boot: <https://docs.spring.io/spring-boot/>
- Spring Security: <https://docs.spring.io/spring-security/reference/>
- springdoc: <https://springdoc.org>

**Banco de dados**
- PostgreSQL Tutorial: <https://neon.com/postgresql/tutorial>
- Exercícios: <https://pgexercises.com>
- Índices: <https://use-the-index-luke.com>
- Documentação: <https://www.postgresql.org/docs/current/>
- Flyway: <https://documentation.red-gate.com/flyway>

**Testes**
- JUnit: <https://docs.junit.org/>
- TDD: <https://martinfowler.com/bliki/TestDrivenDevelopment.html>
- Pirâmide de testes: <https://martinfowler.com/articles/practical-test-pyramid.html>
- Cobertura: <https://martinfowler.com/bliki/TestCoverage.html>
- Testcontainers: <https://java.testcontainers.org>

**Web, segurança e infraestrutura**
- HTTP: <https://developer.mozilla.org/en-US/docs/Web/HTTP>
- Formato de erros: <https://www.rfc-editor.org/rfc/rfc9457>
- CSV: <https://www.rfc-editor.org/rfc/rfc4180>
- Senhas: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
- JWT: <https://jwt.io/introduction>
- Docker: <https://docs.docker.com/get-started/>
- GitHub Actions: <https://docs.github.com/en/actions>

**Algoritmos e design**
- SM-2: <https://super-memory.com/english/ol/sm2.htm>
- FSRS: <https://github.com/open-spaced-repetition>
- Strategy: <https://refactoring.guru/design-patterns/strategy>

**Livros**
- *Spring Start Here*, Laurențiu Spilcă: fases 1 a 5
- *Effective Java*, Joshua Bloch: consulta a partir da fase 2

---

## 6. Quando travar

1. **Leia o erro inteiro.** Num stack trace, procure o último `Caused by` e a primeira linha com `dev.danielfbo.srs`.
2. **Diga em uma frase** o que esperava e o que aconteceu.
3. **Reduza:** qual é o menor caso em que o erro ainda aparece?
4. **Use o debugger** do IntelliJ antes de espalhar `println`.
5. **Pesquise** a mensagem e a documentação da versão que você usa.
6. **Passou de uns 30 minutos?** Peça ajuda, contando o que esperava, o que aconteceu e o que já tentou.

Anote no diário a causa e como a encontrou. O próximo erro parecido vai custar bem menos.
