## Install

```bash
composer require consigliere/signal
```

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