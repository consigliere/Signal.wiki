### Signal
```php
event('signal.emergency', [$message, $param]);
event('signal.alert', [$message, $param]);
event('signal.critical', [$message, $param]);
event('signal.error', [$message, $param]);
event('signal.warning', [$message, $param]);
event('signal.notice', [$message, $param]);
event('signal.info', [$message, $param]);
event('signal.debug', [$message, $param]);
```

### Signal - Using `Event` Facade
```php
use Illuminate\Support\Facades\Event

Event::dispatch('signal.emergency', [$message, $param]);
Event::dispatch('signal.alert', [$message, $param]);
Event::dispatch('signal.critical', [$message, $param]);
Event::dispatch('signal.error', [$message, $param]);
Event::dispatch('signal.warning', [$message, $param]);
Event::dispatch('signal.notice', [$message, $param]);
Event::dispatch('signal.info', [$message, $param]);
Event::dispatch('signal.debug', [$message, $param]);
```