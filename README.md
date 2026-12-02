<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

## About this playground

This repository is an unmodified starter application for the official [Laravel for Rust](https://laravel.com/rust) framework (beta), created with Laravel CLI 0.3.0:

```shell
laravel new laravel-rust-playground --rust
```

It uses `laravel-rust` 0.1.4 with the starter's defaults: Inertia, React, TypeScript, Tailwind, Vite Plus and PostgreSQL. The rest of this README is the framework's own starter README.

### Local setup

Requirements: Rust 1.99 or later, Node.js, Git and Docker. The [installation guide](https://laravel.com/rust/docs/installation) covers the Laravel CLI; without it, run application commands with `cargo run -- <command>`.

```shell
npm install
cp .env.example .env
cargo run -- key:generate   # sets APP_KEY in .env
```

The starter expects PostgreSQL at `postgres://postgres@127.0.0.1/laravel`. For local development, this playground runs it in a Docker container that is published on loopback only and trusts every connection. Use this for local development only:

```shell
docker volume create laravel-rust-playground-pgdata
docker run -d --name laravel-rust-playground-pg \
  -p 127.0.0.1:5432:5432 \
  -v laravel-rust-playground-pgdata:/var/lib/postgresql \
  -e POSTGRES_HOST_AUTH_METHOD=trust -e POSTGRES_DB=laravel \
  postgres:18-alpine
cargo run -- migrate
```

- Stop or start the database with `docker stop laravel-rust-playground-pg` and `docker start laravel-rust-playground-pg`. The container has no restart policy, so it doesn't come back after a reboot until you start it.
- `docker rm laravel-rust-playground-pg` removes the container and keeps the data volume. `docker volume rm laravel-rust-playground-pgdata` deletes the data permanently.

### Running

```shell
laravel dev        # server, queue worker and Vite on http://127.0.0.1:8000
```

To serve the built frontend on another port without Vite:

```shell
npm run build
cargo build
SERVER_PORT=4455 ./target/debug/laravel-rust-playground
```

The health check is at `/up`.

## About Laravel

Laravel for Rust is a full-stack web framework built for ambitious applications. We believe building software should be a productive, rewarding experience from day one. Laravel gives you everything you need out of the box by handling the foundational pieces of modern web development, such as:

- [Simple, fast routing engine](https://laravel.com/rust/docs/routing).
- Modern frontends in React or Vue with [Inertia](https://laravel.com/rust/docs/inertia).
- Expressive [request validation](https://laravel.com/rust/docs/validation).
- Multiple back-ends for [session](https://laravel.com/rust/docs/session) and [cache](https://laravel.com/rust/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/rust/docs/models).
- Database agnostic [schema migrations](https://laravel.com/rust/docs/migrations).
- [Robust background job processing](https://laravel.com/rust/docs/queues).
- [Concurrent task management](https://laravel.com/rust/docs/tasks).
- [Durable, fault-tolerant workflows](https://laravel.com/rust/docs/workflows).
- [Real-time event broadcasting](https://laravel.com/rust/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel for Rust has extensive and thorough [documentation](https://laravel.com/rust/docs), making it a breeze to get started with the framework. If you're new to Laravel for Rust, start with the [installation guide](https://laravel.com/rust/docs/installation).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

Laravel for Rust is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
