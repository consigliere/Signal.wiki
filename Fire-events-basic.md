### Emergency
```php
\Event::fire('signal.emergency', [['message' => $message]]);
```

### Alert
```php
\Event::fire('signal.alert', [['message' => $message]]);
```

### Critical
```php
\Event::fire('signal.critical', [['message' => $message]]);
```

### Error
```php
\Event::fire('signal.error', [['message' => $message]]);

// or

\Event::fire('signal.error', [['message' => $message, 'error' => $error]]); // $error instanceof \Exception
```

### Warning
```php
\Event::fire('signal.warning', [['message' => $message]]);
```

### Notice
```php
\Event::fire('signal.notice', [['message' => $message]]);
```

### Info
```php
\Event::fire('signal.info', [['message' => $message]]);
```

### Debug
```php
\Event::fire('signal.debug', [['message' => $message]]);
```