## Fire events using wrapper 

Example in model class

```php
use App\Components\Signal\Traits\Signal;

class BaseModel extends Model
{
    use Signal;

    protected $fillable = [];
}
```

Event wrapper

```php
# Emergency
$this->fireLog('emergency', $message, ['somethingElse' => $something]);

# Alert
$this->fireLog('alert', $message, []);

# Critical
$this->fireLog('critical', $message);

# Error
$this->fireLog('error', $error->getMessage(), ['error' => $error]); // $error instanceof \Exception

# Warning
$this->fireLog('warning', $message);

# Notice
$this->fireLog('notice', $message);

# Info
$this->fireLog('info', $message);

# Debug
$this->fireLog('debug', $message);

# Custom-debug
$this->fireLog('custom-debug', $message);
```