Event should be wrapped in an configuration array, example of firing events using default package config.

### Emergency
```php
if ((config('signal.logActivity')) && (config('signal.emergency'))) {
    \Event::fire('event.emergency', [['message' => $message]]);
}
```

### Alert
```php
if ((config('signal.logActivity')) && (config('signal.alert'))) {
    \Event::fire('event.alert', [['message' => $message]]);
}
```

### Critical
```php
if ((config('signal.logActivity')) && (config('signal.critical'))) {
    \Event::fire('event.critical', [['message' => $message]]);
}
```

### Error
```php
if ((config('signal.logActivity')) && (config('signal.error'))) {
    \Event::fire('event.error', [['message' => $error->getMessage(), 'error' => $error]]); // Exception handler
}
```

### Warning
```php
if ((config('signal.logActivity')) && (config('signal.warning'))) {
    \Event::fire('event.warning', [['message' => $message]]);
}
```

### Notice
```php
if ((config('signal.logActivity')) && (config('signal.notice'))) {
    \Event::fire('event.notice', [['message' => $message]]);
}
```

### Info
```php
if ((config('signal.logActivity')) && (config('signal.info'))) {
    \Event::fire('event.info', [['message' => $message]]);
}
```

### Debug
```php
if ((config('signal.logActivity')) && (config('signal.debug'))) {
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