Event should be wrapped in an configuration array, example of firing events using default package config.

### Emergency
```php
if ((config('signal.log.activity')) && (config('signal.log.emergency'))) {
    \Event::fire('event.emergency', [['message' => $message]]);
}
```

### Alert
```php
if ((config('signal.log.activity')) && (config('signal.log.alert'))) {
    \Event::fire('event.alert', [['message' => $message]]);
}
```

### Critical
```php
if ((config('signal.log.activity')) && (config('signal.log.critical'))) {
    \Event::fire('event.critical', [['message' => $message]]);
}
```

### Error
```php
if ((config('signal.log.activity')) && (config('signal.log.error'))) {
    \Event::fire('signal.error', [['message' => $message]]);
}

// or

if ((config('signal.log.activity')) && (config('signal.log.error'))) {
    \Event::fire('signal.error', [['message' => $message, 'error' => $error]]); // $error instanceof \Exception
}
```

### Warning
```php
if ((config('signal.log.activity')) && (config('signal.log.warning'))) {
    \Event::fire('event.warning', [['message' => $message]]);
}
```

### Notice
```php
if ((config('signal.log.activity')) && (config('signal.log.notice'))) {
    \Event::fire('event.notice', [['message' => $message]]);
}
```

### Info
```php
if ((config('signal.log.activity')) && (config('signal.log.info'))) {
    \Event::fire('event.info', [['message' => $message]]);
}
```

### Debug
```php
if ((config('signal.log.activity')) && (config('signal.log.debug'))) {
    if (isset($param['construct'])) {
        $query      = $construct->toSql();
        $queryCount = $construct->count();

        \Event::fire('event.debug', [
            ['message' => 'Success get data from ' . $table . ' table, count records "' . $queryCount . '", with query : "' . $query . '"']
        ]);
    } else {
        \Event::fire('event.debug', [['message' => $message]]);
    }
}
```