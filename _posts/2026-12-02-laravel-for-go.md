---
title: "Laravel Go: um dia depois do Rust, o Laravel chega ao Go"
author:
    name: Rogério Lino
    link: https://github.com/rogeriolino
tags:
    - laravel
    - go
    - framework
---

Um dia depois do [Laravel for Rust]({% post_url 2026-12-01-laravel-for-rust %}), a equipe do Laravel anunciou hoje (2 de dezembro) o [Laravel Go](https://laravel.com/go), um framework web full-stack escrito em Go que segue as convenções do Laravel. O anúncio foi feito por Taylor Otwell, que descreve o projeto como "o Laravel reimaginado em Go idiomático".

O projeto é open source (licença MIT, como o Laravel PHP) e está em **beta**. É preciso ter Go 1.27 ou mais recente.

Assim como a versão em Rust, não é uma extensão do PHP nem uma forma de rodar código PHP em Go. É um framework separado, construído sobre `net/http` e goroutines.

### Por que Go?

Segundo o post de lançamento, Rust e Go foram as duas linguagens consideradas quando Taylor decidiu levar o Laravel para outra linguagem. O argumento é que o Go é muito usado no backend, mas não tem um framework full-stack "com baterias incluídas" que se integre ao Inertia com React ou Vue.

Em relação ao Laravel Rust, o próprio anúncio diz que o Laravel Go abre mão de um pouco da sintaxe "mágica", das macros e de um pouco de desempenho bruto ("por pouco!") em troca de código Go idiomático, sem tentar copiar a sintaxe das versões em Rust ou PHP.

### O que vem incluído

Segundo o site oficial, o framework já traz:

- Rotas com handlers, grupos, middleware, resource routes e route model binding;
- Validação com structs Go e um método `Rules`, retornando redirect com erros ou `422` em JSON;
- Models como structs Go, com queries genéricas tipadas e eager loading via `With`. Um relacionamento nunca dispara uma query escondida, o que evita N+1 acidental;
- Migrations em Go compiladas no binário, com suporte a PostgreSQL, MySQL, MariaDB e SQLite;
- Cache (memória, banco e Redis) e storage (disco local e compatível com S3);
- Autenticação, policies, login social (Google, GitHub e Microsoft) e notificações;
- Filas (banco, Redis, Amazon SQS ou Laravel Cloud), com retries, chains e batches;
- Workflows duráveis que rodam nos workers de fila já existentes;
- Pacote `task` para concorrência e trabalho em segundo plano depois da resposta;
- E-mail com transportes para Resend e Amazon SES;
- Broadcasting com um servidor Reverb escrito em Go (`laravel reverb:start`);
- Inertia com React, Vue ou Svelte, incluindo SSR, e views com `html/template`;
- Tracing com OpenTelemetry, feature flags e testes com `go test`.

### Instalação

O Laravel Go usa o novo Laravel CLI. No macOS e no Linux:

```sh
curl -fsSL https://laravel.com/install.sh | sh
```

Depois é só criar a aplicação e escolher Go quando o instalador perguntar a linguagem (ou passar `--go` para pular a pergunta):

```sh
laravel new example-app --go
```

Quem já tem o `laravel` antigo ou o Laravel Herd instalado deve conferir o `PATH`, conforme a [documentação de instalação](https://laravel.com/go/docs/installation).

### Um pouco de código

As rotas lembram bastante as do Laravel PHP:

```go
// routes/web.go
route.Get("/posts", posts.Index)
```

As consultas usam generics e retornam slices tipados:

```go
posts, err := model.Query[models.Post]().
    Where("votes", ">", 100).
    Get(r)
```

E cada passo de um workflow roda uma única vez, com o resultado salvo:

```go
err := run.Do("send welcome", o.sendWelcome)
```

### Pensado para agentes de IA

Assim como no Laravel Rust, o foco em desenvolvimento assistido por IA aparece em todo o anúncio. Taylor pergunta: "na era da IA, por que não escrever em linguagens muito rápidas, com tipagem segura e compiladas?". Novas aplicações já vêm com `AGENTS.md`, `CLAUDE.md` e skills em `.agents/skills/`, e o módulo `go.laravel.com` inclui a documentação correspondente à versão instalada.

### Isso substitui o Laravel PHP?

Não. O Laravel em PHP continua sendo o framework principal. Agora são três opções com a mesma filosofia: PHP, Rust e Go. Como o Laravel Go acabou de sair em beta, vale experimentar com calma antes de levar para produção.

Site oficial: [https://laravel.com/go](https://laravel.com/go)

Documentação: [https://laravel.com/go/docs](https://laravel.com/go/docs)

Anúncio: [https://laravel.com/blog/introducing-laravel-for-go](https://laravel.com/blog/introducing-laravel-for-go)
