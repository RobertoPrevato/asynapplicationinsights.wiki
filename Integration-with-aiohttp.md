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

## List of options
|       Argument       |                                      Type                                      |                                     Description                                     |                        Default                         |
| -------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- | ------------------------------------------------------ |
| app                  | aiohttp.web.Application                                                        | instance of application to monitor                                                  |                                                        |
| instrumentation_key  | str                                                                            | Application Insights instrumentation key                                            |                                                        |
| app_metadata         | asynapplicationinsights.entities.Application                                   | optional metadata about the application                                             | _None_                                                 |
| logging_device       | asynapplicationinsights.entities.LoggingDevice                                 | optional metadata about the logging device                                          | generic instance obtaining information from `platform` |
| time_getter          | Function[] -> datetime                                                         | method used to obtain the current time                                              | method that returns `datetime.utcnow()`                |
| user_getter          | Function[aiohttp.web_request.Request] -> asynapplicationinsights.entities.User | method used to specify request user and session                                     | _None_                                                 |
| is_success_request   | Function[int] -> bool                                                          | method used to determine whether a request was processed with success               | _see description_                                      |
| is_handled_exception | Function[Exception] -> (bool, int)                                             | method used to determine whether an exception is handled and should be logged to AI | _see description_                                      |
| requests_filter      | Function[aiohttp.web_request.Request] -> bool                                  | method used to filter requests from telemetry collection                            | _None_                                                 |
| loop                 | AbstractEventLoop                                                              | asyncio loop                                                                        | loop returned by `asyncio.get_event_loop()`            |

#### is_success_request
This parameter lets specify which response status codes should be logged as 'request handled successfully' from server's point of view. By default, all response codes minor than 400 or included in _{401, 403, 404, 405}_ are considered to be handled successfully.

#### is_handled_exception
This parameter lets specify whether an `Exception` is handled and should be logged as system exception to Application Insights (additionally to being logged as _failed request_).
Scenario:
1. you defined custom exceptions in domain object or business layer: they are abstracted from HTTP protocol (so they are not of HTTPException type.
1. you need to log them as failed requests, with specific HTTP statuses (this is something you front-end layer knows about, not the business layer), but obviously not as system exceptions

If defined, this parameter must be a function like in this example:

```python
    def is_handled_exception(exception):
        if isinstance(exception, ObjectNotFound):
            return True, 404

        if isinstance(exception, InvalidArgument):
            return True, 400

        if isinstance(exception, ForbiddenException):
            return True, 403

        if isinstance(exception, UnauthorizedException):
            return True, 401

        if isinstance(exception, AcceptedException):
            return True, 202

        return False, 500
```

#### user_getter
This parameter lets specify [user and session context](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-usage-overview) for logged requests, according to your service's notion of unique users and sessions. It is a function that gets called with a request as input, after it has been processed by others middlewares, so that user context can be populated and logged request processing time includes this operation.

**Note** the [official Application Insights documentation](https://github.com/Microsoft/ApplicationInsights-Home/blob/master/EndpointSpecs/Schemas/Docs/ContextTagKeys.md) says that user id is used for anonymous users, while account id for known users.

_The following context keys (tags) are set when user context is specified_
* ai.user.accountId
* ai.user.id
* ai.session.id

## Define logic to include user and session id information in telemetry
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
                    '555',  # anonymous user id
                    '1234') # session id

    # app is an instance of aiohttp.web.Application:
    use_application_insights(app, 'YOUR INSTRUMENTATION KEY', user_getter=user_getter)
```
