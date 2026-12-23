# Data Export

[![License](https://img.shields.io/badge/license-MIT-brightgreen.svg)](LICENSE)
[![Stable](https://poser.pugx.org/laravel-enso/data-export/version)](https://packagist.org/packages/laravel-enso/data-export)
[![Downloads](https://poser.pugx.org/laravel-enso/data-export/downloads)](https://packagist.org/packages/laravel-enso/data-export)
[![PHP](https://img.shields.io/badge/php-8.2%2B-777bb4.svg)](composer.json)
[![Issues](https://img.shields.io/github/issues/laravel-enso/data-export.svg)](https://github.com/laravel-enso/data-export/issues)
[![Merge Requests](https://img.shields.io/github/issues-pr/laravel-enso/data-export.svg)](https://github.com/laravel-enso/data-export/pulls)

## Description

Data Export adds tracked XLSX export generation to Enso.

The package stores export state and progress, attaches the generated file to the Enso files system, supports both asynchronous query-based exports and synchronous in-memory exporters, and notifies users when the export finishes or fails.

It is designed for backoffice flows where long-running exports should be observable, cancellable, and retained for a configurable period.

## Installation

Use OpenSpout 5.16.1 or later in the 5.x series for the [ODS and XLSX reader security fix](https://github.com/openspout/openspout/security/advisories/GHSA-84qc-g7hh-cwgg). OpenSpout 4.x remains compatible but does not include this fix.

Install the package:

```bash
composer require laravel-enso/data-export
```

Run the package migrations:

```bash
php artisan migrate
```

Optional publishes:

```bash
php artisan vendor:publish --tag=data-export-config
php artisan vendor:publish --tag=data-export-mail
```

Default configuration:

```php
return [
    'rowLimit' => env('EXPORT_ROW_LIMIT', 1000000),
    'retainFor' => (int) env('EXPORT_RETAIN_FOR', 60),
];
```

The package schedules `enso:data-export:purge` daily.

## Features

- Asynchronous XLSX exports based on a query builder.
- Synchronous export support for classic Enso Excel exporters.
- Export progress tracking and IO broadcasting support.
- File attachment and cleanup integration through `laravel-enso/files`.
- Shared mail layout and preview registration through `laravel-enso/mails`, including a download link for finalized files.
- Hooks for setup, teardown, custom notifications, custom row actions, and custom sheet names.
- Cancel endpoint and automatic retention purge.

## Usage

Implement the asynchronous exporter contract:

```php
use Illuminate\Database\Eloquent\Builder;
use LaravelEnso\DataExport\Contracts\ExportsExcel;

class OrdersExport implements ExportsExcel
{
    public function filename(): string
    {
        return 'orders.xlsx';
    }

    public function heading(): array
    {
        return ['Id', 'Number'];
    }

    public function query(): Builder
    {
        return Order::query();
    }

    public function attributes(): array
    {
        return ['id', 'number'];
    }

    public function mapping($row): array
    {
        return [$row->id, $row->number];
    }
}
```

Dispatch the export through the model:

```php
use LaravelEnso\DataExport\Models\Export;

Export::excel(new OrdersExport());
```

## API

### HTTP routes

- `PATCH api/export/{export}/cancel`

Route name:

- `export.cancel`

### Artisan commands

- `enso:data-export:purge`

### Extension points

- `BeforeHook`
- `AfterHook`
- `CustomCount`
- `CustomMax`
- `CustomMin`
- `CustomRowAction`
- `CustomSheetName`
- `Notifies`

### Adaptive chunking for asynchronous XLSX exports

The iterator starts with a range based on the span of the model's integer primary keys. If the export query matches too many rows in that range, the iterator narrows it before loading records. This lets the exporter cover sparse key ranges efficiently while limiting the size of dense chunks.

Set `EXPORT_OPTIMAL_CHUNK` to configure `enso.exports.optimalChunk` (default `5000`). To override this setting for one asynchronous exporter, implement `LaravelEnso\DataExport\Contracts\CustomChunkSize` and return a positive integer from `chunkSize(): int`. The value is a limit used by the adaptive iterator. `EXPORT_ROW_LIMIT` controls how many rows go into an XLSX sheet.

### Retained exports

An application can mark a completed export as `LaravelEnso\DataExport\Enums\Statuses::Retained`. The expiration query excludes retained exports, so the scheduled `enso:data-export:purge` command skips them regardless of `EXPORT_RETAIN_FOR`. The package also excludes this status from its deletable states.

## Depends On

Required Enso packages:

- [`laravel-enso/core`](https://docs.laravel-enso.com/backend/core.html) [↗](https://github.com/laravel-enso/core)
- [`laravel-enso/enums`](https://docs.laravel-enso.com/backend/enums.html) [↗](https://github.com/laravel-enso/enums)
- [`laravel-enso/files`](https://docs.laravel-enso.com/backend/files.html) [↗](https://github.com/laravel-enso/files)
- [`laravel-enso/helpers`](https://docs.laravel-enso.com/backend/helpers.html) [↗](https://github.com/laravel-enso/helpers)
- [`laravel-enso/io`](https://docs.laravel-enso.com/backend/io.html) [↗](https://git.xtelecom.ro/laravel-enso/io)
- [`laravel-enso/mails`](https://github.com/laravel-enso/mails) [↗](https://github.com/laravel-enso/mails)
- [`laravel-enso/track-who`](https://docs.laravel-enso.com/backend/track-who.html) [↗](https://github.com/laravel-enso/track-who)

Optional Enso companion package:

- [`laravel-enso/excel`](https://docs.laravel-enso.com/backend/excel.html) [↗](https://github.com/laravel-enso/excel)

Required external package:

- [`openspout/openspout`](https://github.com/openspout/openspout) [↗](https://github.com/openspout/openspout)

## Contributions

are welcome. Pull requests are great, but issues are good too.

Thank you to all the people who already contributed to Enso!
