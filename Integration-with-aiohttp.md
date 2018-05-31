The library includes a middleware for web applications implemented using `aiohttp` web framework and an helper function to register the middleware and dispose resources upon application shutdown.

```python
from asynapplicationinsights.aiohttp import use_application_insights

instrumentation_key = '<YOUR INSTRUMENTATION KEY>'

# app is an instance of aiohttp.web.Application
use_application_insights(app, instrumentation_key)
```