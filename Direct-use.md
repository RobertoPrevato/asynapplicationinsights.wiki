This page describes how to use a client for Azure Application Insights directly, in code.

## Methods
### track_event
Logs a single event.

```python
    async def track_event(self,
                          name,
                          properties=None,
                          measurements=None,
                          *,
                          operation: Optional[Operation] = None,
                          session: Optional[Session] = None,
                          user: Optional[User] = None):
        """
        Logs a single event.
        :param name: event name
        :param properties: event properties
        :param measurements: event measurements
        :param operation: optional operation tags to log
        :param session: optional session tags to log
        :param user: optional user tags to log
        """
```

### track_exception
Tracks a single exception, trying to obtain information from `sys.exc_info` if type, value and traceback are not given.

```python
    async def track_exception(self,
                              type=None,
                              value=None,
                              tb=None,
                              properties=None,
                              measurements=None,
                              *,
                              operation: Optional[Operation] = None,
                              session: Optional[Session] = None,
                              user: Optional[User] = None,
                              skip_frames: Optional[int] = None):
        """
        Tracks a single exception, trying to obtain information from sys.exc_info if type, value and traceback
        are not given.
        :param type: exception type
        :param value: exception value
        :param tb: traceback object
        :param properties: optional properties
        :param measurements: optional measurements
        :param operation: optional operation tags to log
        :param session: optional session tags to log
        :param user: optional user tags to log
        :param skip_frames: optional number of stack frames to be skipped from log
        """
```

### track_trace
```python
    async def track_trace(self,
                          name,
                          properties=None,
                          severity:int=1,
                          *,
                          operation: Optional[Operation] = None,
                          session: Optional[Session] = None,
                          user: Optional[User] = None):
        """
        Logs a single trace.
        :param name: trace name
        :param properties: trace properties
        :param severity: severity level, refer to entities.TraceSeverity class
        :param operation: optional operation tags to log
        :param session: optional session tags to log
        :param user: optional user tags to log
        """
```

### track_metric
```python
    async def track_metric(self,
                           name: str,
                           value: float,
                           kind: DataPointKind = None,
                           count: Optional[int] = None,
                           min: Optional[float] = None,
                           max: Optional[float] = None,
                           std_dev: Optional[float] = None,
                           properties: Optional[dict] = None,
                           *,
                           operation: Optional[Operation] = None,
                           session: Optional[Session] = None,
                           user: Optional[User] = None
                           ):
        """
        Logs a single metric; measurement or aggregation data.
        :param name: metric name
        :param value: metric value
        :param kind: metric kind (Measurement | Aggregation)
        :param count: optional count
        :param min: optional minimum value
        :param max: optional maximum value
        :param std_dev: optional standard deviation
        :param properties: optional extra properties to log
        :param operation: optional operation tags to log
        :param session: optional session tags to log
        :param user: optional user tags to log
        """
```

### track_request
Logs a single web request.

```python
    async def track_request(self,
                            _id: str,
                            name: str,
                            url: str,
                            success: bool,
                            start_time: datetime=None,
                            duration:Optional[int]=None,
                            response_code:Union[str, int]=None,
                            http_method: str=None,
                            properties: Optional[dict]=None,
                            measurements: Optional[dict]=None,
                            *,
                            operation: Optional[Operation] = None,
                            session: Optional[Session] = None,
                            user: Optional[User] = None
                            ):
        """
        Logs a single HTTP request captured by a web application.
        :param _id: telemetry id assigned to the request
        :param name: the name of request to log
        :param url: actual URL
        :param success: whether the request was processed with success
        :param start_time: request start time when received by the app server
        :param duration: the number of milliseconds it took to process the request
        :param response_code: response code
        :param http_method: request HTTP method
        :param properties: set of custom properties to store
        :param measurements: set of custom measurements to store
        """
```

### track_

## Code example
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
        await client.track_metric('Something', 200)

    await client.track_request(str(uuid.uuid4()),
                               'Example',
                               'http://localhost:44555/like/123456',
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
