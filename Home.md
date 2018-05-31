# Welcome to asynapplicationinsights wiki!
The official [Python SDK](https://github.com/Microsoft/ApplicationInsights-Python) for [Application Insights](https://azure.microsoft.com/en-us/services/application-insights/) from Microsoft is designed to work with both 2.x and 3.x versions of Python language.

This repository contains an unofficial Python SDK for Application Insights with support for `asyncio` and `async/await` syntax, targeting Python >=3.6.

## Features
* asyncio and async/await support
* web requests to Application Insights REST api are done using `aiohttp` HTTP client
* queued messages can be flushed in groups of 500 (like in the official Python SDK)
* middleware for `aiohttp` web framework

## Installation
```bash
pip install asynapplicationinsights
```
