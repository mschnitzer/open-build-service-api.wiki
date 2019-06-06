The `Connection` module is being used to establish a connection to a Build Service instance.

## Introduction

This module is being used to connect and authenticate to a Build Service instance and holds a relation to all other modules of this library. All other modules can be accessed via an `OpenBuildServiceAPI::Connection` instance.

## How to Use

A simple connection to the main Build Service instance can be established via:

```ruby
api = OpenBuildServiceAPI::Connection.new(username, password)
```

The username and password have to match the credentials you haved used on that Build Service instance.

### Available Options

[will follow]