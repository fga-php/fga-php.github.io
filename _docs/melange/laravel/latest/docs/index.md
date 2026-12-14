---
title: "Laravel + Melange"
description: "The complete Laravel integration for PostgreSQL-native fine-grained authorization."
navigation:
  group: "Getting Started"
  priority: 10
  label: "Overview"
---
# Laravel + Melange

`fga-php/melange-laravel` is the batteries-included path: a Laravel application, a PostgreSQL database, and Melange compiling your authorization model into SQL functions.

It is the only complete framework integration today, and it is the reference implementation for future integrations.

## What you get

The package gives your Laravel application a complete authorization layer backed by PostgreSQL. There is no separate authorization service to run and no tuple synchronization to maintain: your existing tables stay the source of truth, and checks run in the same database as your application.

In practice, that means:

- **Permission checks in your application code.** Use the `Fga` facade or the manager to check one permission, evaluate several at once, or retrieve a full decision.
- **Eloquent models as identities.** Add `HasFgaIdentity` to a model and use it as a subject or resource without constructing identifiers by hand.
- **Gates and Blade without policies.** `@can('can_read', $document)`, `Gate::allows()`, and `$user->can()` delegate straight to FGA; write a plain policy only when you need custom logic.
- **Query-level filtering.** Use `accessibleBy()` to return only the records a user is allowed to see, instead of checking permissions row by row.
- **Tools for understanding decisions.** Search relationships, explain why a decision was made, and expand a subject or resource tree.
- **Artisan workflows.** Manage the Melange schema with `melange:*` commands, and run checks, explanations, and searches with `fga:*`.
- **Fast tests.** Swap in `Fga::fake()` to test authorization without a PostgreSQL connection.

## What you need to do

Once the package is installed, you only need to define your schema and create and maintain a tuples view. The package handles the rest.

1. **Define your schema.** Describe your domain's types, relations, and permissions in `melange/schema.fga`.
2. **Create and maintain the tuples view.** Add a `melange_tuples` view that maps your existing tables and relationships to the five columns Melange expects. Update it whenever your relationships or model change.
3. **Apply the schema.** Run `php artisan melange:migrate` to compile the schema into PostgreSQL functions, or use `php artisan melange:migration` if you prefer to commit the generated SQL.

After that, use `Fga::allows()`, `@can`, `accessibleBy()`, and the other helpers directly in your application. The package wires the compiled functions into Laravel's manager, gates, commands, and test fake for you.

## Requirements

- PHP 8.5 or 8.6
- Laravel 12 or 13
- PostgreSQL 14+ with `pdo_pgsql`
- The Melange CLI 0.11.0 for the `melange:*` commands

## When this is a good fit

- You are already on Laravel and PostgreSQL.
- You want authorization checks to see uncommitted changes in the current transaction.
- You do not want to run and operate a separate authorization service.
- You want the authorization model, migrations, and generated code to live with the rest of the application.

## When to choose something else

- You need a centralized authorization service shared by many languages and services: look at [OpenFGA](/openfga).
- You already have a policy decision point that speaks AuthZEN: see [AuthZEN](/authzen).
- You are not on Laravel: use the core packages directly and read [Choose your stack](/guides/choose-your-stack).

## Read next

- **[Installation](/melange/laravel/latest/docs/installation)** — Install the package, publish the stubs, and run a first check.
- **[Configuration](/melange/laravel/latest/docs/configuration)** — Every driver, CLI, and generation setting.
- **[Schema & tuples](/melange/laravel/latest/docs/schema-and-tuples)** — Model the domain and map existing tables into `melange_tuples`.

> **Pre-1.0**
>
> The package is at 0.8.0. Pin the version in `composer.json`, review the changelog before upgrading, and treat the public API as stabilizing rather than stable.
