The library includes a middleware for web applications implemented using `aiohttp` web framework.

```python
from asynapplicationinsights.aiohttp import use_application_insights

instrumentation_key = '<YOUR INSTRUMENTATION KEY>'

# app is an instance of aiohttp.web.Application
use_application_insights(app, instrumentation_key)
```

The middleware logs every web request and exceptions that might happen while processing requests, and attaches an instance of telemetry client to the application object. **Note:** the middleware should be registered before any other middleware, to measure the time spent in other middlewares when telemetry information is collected.

Messages are queued in a `asyncio` queue and flushed when the queue reaches `500` messages and when the application stops. It is also possible to flush messages using:

```python
await app.ai_client.flush()
```

## Optional but recommended
### Define logic to include user and session id information in telemetry
Azure Application Insights include features for service usage analysis, [including users and sessions](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-usage-overview). To include user and session information for requests logged on the server side, it's possible to define the function that, given a request, returns an object with such information.

```python
from asynapplicationinsights.aiohttp import use_application_insights
from asynapplicationinsights.entities import User

def somewhere_later_in_code():
    # ...
    def user_getter(request) -> User:
        #
        # NOTE: implement here your logic to return user context information by request,
        # integrate with your authentication strategy; read context from request object
        return User('11',   # account id
                    '555',  # anonymous user id (see note below)
                    '1234') # session id

    # app is an instance of aiohttp.web.Application:
    use_application_insights(app, 'YOUR INSTRUMENTATION KEY', user_getter=user_getter)
```

#### Note about account id and anonymous user id
Application Insights documentation says to either provide an account id or an 'anonymous user id'; it's a bit unclear to me why user and account id are treated as mutually exclusive, but that's it. I didn't try, yet, to populate both and see what happens (_TODO_).