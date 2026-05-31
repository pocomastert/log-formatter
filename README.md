# log-formatter

Structured logging formatters for Python.

## Usage

```python
import logging
from log_formatter import JSONFormatter, ColoredFormatter

handler = logging.StreamHandler()
handler.setFormatter(JSONFormatter())
logger = logging.getLogger()
logger.addHandler(handler)
```
