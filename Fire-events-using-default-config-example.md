Event should be wrapped in an configuration array, example of firing events using default package config.

```php
use Illuminate\Support\Facades\Event;
```

### Emergency
```php
if ((config('signal.log.activity')) && (config('signal.log.emergency'))) {
    Event::dispatch('event.emergency', [['message' => $message]]);
}
```

### Alert
```php
if ((config('signal.log.activity')) && (config('signal.log.alert'))) {
    Event::dispatch('event.alert', [['message' => $message]]);
}
```

### Critical
```php
if ((config('signal.log.activity')) && (config('signal.log.critical'))) {
    Event::dispatch('event.critical', [['message' => $message]]);
}
```

### Error
```php
if ((config('signal.log.activity')) && (config('signal.log.error'))) {
    Event::dispatch('signal.error', [['message' => $message]]);
}

// or

if ((config('signal.log.activity')) && (config('signal.log.error'))) {
    Event::dispatch('signal.error', [['message' => $message, 'error' => $error]]); // $error instanceof \Exception
}
```

### Warning
```php
if ((config('signal.log.activity')) && (config('signal.log.warning'))) {
    Event::dispatch('event.warning', [['message' => $message]]);
}
```

### Notice
```php
if ((config('signal.log.activity')) && (config('signal.log.notice'))) {
    Event::dispatch('event.notice', [['message' => $message]]);
}
```

### Info
```php
if ((config('signal.log.activity')) && (config('signal.log.info'))) {
    Event::dispatch('event.info', [['message' => $message]]);
}
```

### Debug
```php
if ((config('signal.log.activity')) && (config('signal.log.debug'))) {
    if (isset($param['construct'])) {
        $query      = $construct->toSql();
        $queryCount = $construct->count();

        Event::dispatch('event.debug', [
            ['message' => 'Success get data from ' . $table . ' table, count records "' . $queryCount . '", with query : "' . $query . '"']
        ]);
    } else {
        Event::dispatch('event.debug', [['message' => $message]]);
    }
}
```