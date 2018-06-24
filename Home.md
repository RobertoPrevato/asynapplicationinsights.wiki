# Welcome to asynapplicationinsights wiki!
The official [Python SDK](https://github.com/Microsoft/ApplicationInsights-Python) for [Application Insights](https://azure.microsoft.com/en-us/services/application-insights/) from Microsoft is designed to work with both 2.x and 3.x versions of Python language.

This repository contains an unofficial Python SDK for Application Insights with support for `asyncio` and `async/await` syntax, targeting Python >=3.6 and also taking advantage of support for type hinting, available since recent versions of Python language.

The preparation of this library has been described here: [https://robertoprevato.github.io/Using-Azure-Application-Insights-with-aiohttp/](https://robertoprevato.github.io/Using-Azure-Application-Insights-with-aiohttp/).

## Features
* asyncio and async/await support
* support for type hinting from `typing` built-in module
* web requests to Application Insights REST api are done using `aiohttp` HTTP client
* queued messages can be flushed in groups of 500 (like in the official Python SDK)
* middleware for `aiohttp` web framework

## How to use
* [using the client for Application Insights directly](https://github.com/RobertoPrevato/asynapplicationinsights/wiki/Direct-use)
* [using the included middleware](https://github.com/RobertoPrevato/asynapplicationinsights/wiki/Integration-with-aiohttp) for [aiohttp](https://docs.aiohttp.org/en/stable/web.html) web framework

## Installation
```bash
pip install asynapplicationinsights
```
