## Direct use
This example shows how to use a client for Azure Application Insights directly.

```python
import uuid
import asyncio
from asynapplicationinsights.telemetry import AsyncTelemetryClient
from asynapplicationinsights.channel.aiohttpchannel import AiohttpTelemetryChannel

instrumentation_key = '<YOUR INSTRUMENTATION KEY>'

client = AsyncTelemetryClient(instrumentation_key,
                              AiohttpTelemetryChannel())

loop = asyncio.get_event_loop()


async def go():
    client = AsyncTelemetryClient(instrumentation_key,
                                  AiohttpTelemetryChannel())

    await client.track_event('Example',
                             measurements={
                                 'speed': 55.5
                             })

    await client.track_trace('Foo', {'foo': 'power'}, 2)

    for _ in range(10):
        await asyncio.sleep(0.005)
        await client.track_metric('Something',
                                  randint(0, 200))

    await client.track_request(str(uuid.uuid4()),
                               'Example',
                               'http://localhost:44666/like/123456',
                               True,
                               datetime.utcnow() + timedelta(seconds=-10),
                               duration=125,
                               response_code=200,
                               http_method='GET'
                               )

    try:
        x = 100 / 0
    except:
        await client.track_exception()

    await client.flush()
    await client.dispose()


loop.run_until_complete(go())

```

## aiohttp middleware
The library includes a middleware for web applications implemented using `aiohttp` web framework.

```python
from asynapplicationinsights.aiohttp import use_application_insights

instrumentation_key = '<YOUR INSTRUMENTATION KEY>'

# app is an instance of aiohttp.web.Application
use_application_insights(app, instrumentation_key)
```