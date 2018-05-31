The library includes a middleware for web applications implemented using `aiohttp` web framework.

```python
from asynapplicationinsights.aiohttp import use_application_insights

instrumentation_key = '<YOUR INSTRUMENTATION KEY>'

# app is an instance of aiohttp.web.Application
use_application_insights(app, instrumentation_key)
```

The middleware logs every web request and exceptions that might happen while processing requests, and attaches an instance of telemetry client to the application object. Messages are queued in a `asyncio` queue and flushed when the queue reaches `500` messages and when the application stops. It is also possible to flush messages using:

```python
await app.ai_client.flush()
```