```php
use Illuminate\Support\Facades\Event;
```

### Emergency
```php
Event::dispatch('signal.emergency', [['message' => $message]]);
```

### Alert
```php
Event::dispatch('signal.alert', [['message' => $message]]);
```

### Critical
```php
Event::dispatch('signal.critical', [['message' => $message]]);
```

### Error
```php
Event::dispatch('signal.error', [['message' => $message]]);

// or

Event::dispatch('signal.error', [['message' => $message, 'error' => $error]]); // $error instanceof \Exception
```

### Warning
```php
Event::dispatch('signal.warning', [['message' => $message]]);
```

### Notice
```php
Event::dispatch('signal.notice', [['message' => $message]]);
```

### Info
```php
Event::dispatch('signal.info', [['message' => $message]]);
```

### Debug
```php
Event::dispatch('signal.debug', [['message' => $message]]);
```