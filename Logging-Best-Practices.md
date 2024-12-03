# Python Logging Best Practices

## Core Principles

### 1. Logger Configuration
Always configure loggers at the module level using `logging.getLogger(__name__)`. This creates a hierarchical logger structure that matches your Python package hierarchy.

```python
import logging

# Module-level logger
logger = logging.getLogger(__name__)
```

### 2. Log Level Usage

- **DEBUG**: Detailed information for debugging
- **INFO**: General operational events
- **WARNING**: Unexpected but handled situations
- **ERROR**: Serious problems that need attention
- **CRITICAL**: System is unusable

### 3. Structured Logging Format

Always use a consistent logging format that includes:
- Timestamp
- Log level
- Module/Logger name
- Message

```python
import logging.config

logging_config = {
    'version': 1,
    'formatters': {
        'standard': {
            'format': '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
            'datefmt': '%Y-%m-%d %H:%M:%S'
        }
    },
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
            'formatter': 'standard',
            'level': 'INFO'
        },
        'file': {
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': 'app.log',
            'formatter': 'standard',
            'level': 'DEBUG',
            'maxBytes': 10485760,  # 10MB
            'backupCount': 5
        }
    },
    'loggers': {
        '': {  # Root logger
            'handlers': ['console', 'file'],
            'level': 'DEBUG',
            'propagate': True
        }
    }
}

logging.config.dictConfig(logging_config)
```

### 4. Exception Logging

Always include stack traces when logging exceptions:

```python
try:
    problematic_function()
except Exception:
    logger.exception("Error in problematic_function")  # Automatically includes stack trace
```

### 5. Performance Considerations

Use lazy string formatting with logging:

```python
# Good - string formatting happens only if this log level is enabled
logger.debug("User %s performed %s operation", user_id, operation)

# Bad - string formatting happens regardless of log level
logger.debug(f"User {user_id} performed {operation} operation")
```

### 6. Contextual Logging

Use extra fields for structured logging:

```python
logger.info("Processing order", extra={
    'order_id': order.id,
    'customer_id': order.customer_id,
    'amount': order.amount
})
```

### 7. Security Considerations

- Never log sensitive information (passwords, tokens, PII)
- Use masking for sensitive fields
- Implement proper log file permissions

```python
def mask_sensitive_data(data, fields_to_mask):
    """Mask sensitive fields in logging data."""
    masked_data = data.copy()
    for field in fields_to_mask:
        if field in masked_data:
            masked_data[field] = '****'
    return masked_data

# Usage
sensitive_data = {'user': 'john', 'password': 'secret123'}
logger.info("User data: %s", mask_sensitive_data(sensitive_data, ['password']))
```

### 8. Testing

Include logging assertions in your tests:

```python
import unittest
from unittest.mock import patch

class TestLogging(unittest.TestCase):
    @patch('logging.getLogger')
    def test_error_logging(self, mock_logger):
        # Your test code here
        mock_logger.return_value.error.assert_called_once_with(
            "Expected error message"
        )
```

### 9. Log Management

- Implement log rotation to manage disk space
- Configure appropriate log levels for different environments
- Set up log aggregation for centralized logging
- Monitor log volume and patterns