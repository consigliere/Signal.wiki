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
$this->fireLog('emergencyOrError', $message, ['somethingElse' => $something]);

# Alert
$this->fireLog('alertOrError', $message, []);

# Critical
$this->fireLog('criticalOrError', $message);

# Error
$this->fireLog('error', $error->getMessage(), ['error' => $error]); // $error instanceof \Exception

# Warning
$this->fireLog('warningOrError', $message);

# Notice
$this->fireLog('noticeOrError', $message);

# Info
$this->fireLog('infoOrError', $message);

# Debug
$this->fireLog('debugOrError', $message);
```