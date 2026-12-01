---
title: "Laravel for Rust: o Laravel reescrito em Rust"
author:
    name: Rogério Lino
    link: https://github.com/rogeriolino
tags:
    - laravel
    - rust
    - framework
---

A equipe do Laravel anunciou hoje (1º de dezembro) o [Laravel for Rust](https://laravel.com/rust), um framework web full-stack escrito do zero em Rust que segue as convenções do Laravel. Rotas, models, filas, autenticação e o resto do ecossistema que conhecemos do PHP agora têm uma versão compilada.

O projeto é open source (licença MIT) e mantido pela organização Laravel no GitHub. A versão mais recente publicada no crates.io é a 0.1.2, então ainda estamos falando de algo pré-1.0.

Vale deixar claro: não é uma extensão do PHP nem uma forma de rodar código PHP em Rust. É um framework separado, em Rust idiomático, que reaproveita a experiência de desenvolvimento do Laravel.

### O que vem incluído

Segundo o site oficial, o framework já traz:

- Rotas com handlers assíncronos, middleware e resource routes;
- Validação declarativa em structs;
- Models com colunas tipadas em tempo de compilação, relacionamentos e scopes;
- Migrations com uma única API para PostgreSQL, MySQL e SQLite;
- Cache (memória, banco e Redis) e storage (disco local e S3);
- Autenticação, policies, login social e notificações (e-mail, SMS e Slack);
- Filas (banco, Redis ou Amazon SQS), agendamento e workflows duráveis;
- Broadcasting via WebSockets/Reverb;
- Inertia com React, Vue ou Svelte, incluindo SSR;
- Templates com sintaxe Jinja e testes HTTP que rodam em paralelo.

Por baixo, ele usa [Tokio](https://tokio.rs/) e [Axum](https://github.com/tokio-rs/axum).

### Instalação

A aplicação é criada pelo próprio instalador do Laravel:

```sh
laravel new example-app --rust
```

### Um pouco de código

Quem já usou Laravel vai reconhecer a cara das rotas:

```rust
// src/routes/web.rs
route.get("/posts", posts::index);
```

As consultas são checadas pelo compilador:

```rust
.filter(Post::votes.gt(100))
.order_by(Post::published_at.desc())
```

E os workflows podem ficar dias rodando, sobrevivendo a deploys e reinícios:

```rust
run.step("send welcome", self.send_welcome()).await?;
run.sleep(3.days()).await?;
```

### Pensado para agentes de IA

Um ponto curioso do anúncio: segundo o FAQ, não é preciso saber Rust para usar o framework. A proposta é um futuro em que agentes de código escrevem a maior parte do código e o compilador faz a verificação. Novas aplicações já vêm com `AGENTS.md`, `CLAUDE.md` e skills em `.agents/skills/`, e o crate inclui a documentação correspondente à versão do `Cargo.lock`.

### E o desempenho?

O site publica um benchmark comparando com o Laravel PHP no Laravel Cloud: cerca de 1.774 req/s contra 97 req/s, e 16 MB de memória contra 134 MB. Os números são da própria equipe do Laravel e não foram verificados de forma independente.

### Isso substitui o Laravel PHP?

Não. O Laravel em PHP continua sendo o framework principal, e o Laravel for Rust é uma alternativa para quem quer um binário compilado, mais leve e com checagem de tipos em tempo de compilação. Como o projeto acabou de sair e ainda está na série 0.x, vale experimentar com calma antes de levar para produção.

Site oficial: [https://laravel.com/rust](https://laravel.com/rust)

Código-fonte: [https://github.com/laravel/rust](https://github.com/laravel/rust)

Crate: [https://crates.io/crates/laravel-rust](https://crates.io/crates/laravel-rust)
