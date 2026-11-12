# SRS API

API REST de **repetição espaçada** (*spaced repetition*): baralhos, cartões e revisões agendadas por algoritmos como **FSRS** e **SM-2**, no estilo de aplicativos de flashcards.

> 🚧 Em fase inicial: por enquanto o repositório contém apenas a estrutura planejada.

## Funcionalidades previstas

- Cadastro e autenticação com JWT
- CRUD de baralhos e cartões, com cada usuário vendo apenas os próprios dados
- Revisão de cartões com agendamento pelo FSRS (SM-2 como alternativa)
- Estatísticas: revisões por dia, taxa de retenção, carga prevista
- Importação de cartões via CSV/TSV
- Documentação OpenAPI

## Estrutura

Organização por funcionalidade (*package by feature*):

```
src/main/java/.../srs/
├── auth/       # usuários, cadastro, login, emissão de tokens
├── deck/       # baralhos
├── card/       # cartões
├── review/     # registro de revisões
├── scheduler/  # algoritmos de agendamento (puros, sem Spring)
├── stats/      # consultas agregadas
├── importer/   # importação de arquivos
├── config/     # segurança, CORS, perfis
└── common/     # tratamento de erros e utilitários
src/main/resources/db/migration/   # migrações Flyway
http/                              # requisições de exemplo
```

## Stack

`Java` · `Spring Boot` · `Spring Security` · `Spring Data JPA` · `PostgreSQL` · `Flyway` · `Testcontainers` · `Docker`
