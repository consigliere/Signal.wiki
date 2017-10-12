### Emergency
```php
\Event::fire('event.emergency', [['message' => $message]]);
```

### Alert
```php
\Event::fire('event.alert', [['message' => $message]]);
```

### Critical
```php
\Event::fire('event.critical', [['message' => $message]]);
```

### Error
```php
\Event::fire('event.error', [['message' => $param['e']->getMessage()]]); // use try - catch to get error message
```

### Warning
```php
\Event::fire('event.warning', [['message' => $message]]);
```

### Notice
```php
\Event::fire('event.notice', [['message' => $message]]);
```

### Info
```php
\Event::fire('event.info', [['message' => $message]]);
```

### Debug
```php
\Event::fire('event.debug', [['message' => $message]]);
```