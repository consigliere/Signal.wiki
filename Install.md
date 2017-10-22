## Install

```bash
composer require consigliere/signal
```

Starting v0.3.1 signal support of package auto-discovery, `Add into service provider array in ./config/app.php` are optional for version >= v0.3.1.

### Add into service provider array in ./config/app.php

```php
'providers' => [
    // ...
    App\Components\Signal\Providers\SignalServiceProvider::class,
    // ...
],
```

## Migration

```bash
php artisan migrate
```

## Publish config

```bash
php artisan vendor:publish --tag=config-signal
```