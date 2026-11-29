# Configuration

Temporal-boost uses environment variables for defaults and provides explicit application and worker
configuration. This guide covers the available options, their precedence, and when they are read.

## Table of Contents

- [Environment Loading](#environment-loading)
- [Temporal SDK Client Environment Configuration](#temporal-sdk-client-environment-configuration)
- [Temporal Client Configuration](#temporal-client-configuration)
- [Worker Configuration](#worker-configuration)
- [Prometheus Metrics Configuration](#prometheus-metrics-configuration)
- [Runtime Configuration](#runtime-configuration)
- [Configuration Priority](#configuration-priority)
- [Configuration Examples](#configuration-examples)

## Environment Loading

`temporal_boost.temporal.config` reads environment variables once, when the package is first imported.
Set the environment before importing `temporal_boost` or any module that imports it. Changing
`os.environ` afterward does not update these constants, even for a newly constructed app or builder.
To select different settings after import, pass explicit arguments or configure the worker before
initialization; see [when configuration becomes fixed](#when-configuration-becomes-fixed).

The package does not load `.env` files automatically. Load one before importing the package, or
prepare the process environment externally. See the [startup example](#using-configuration-files).
The installed `temporal-boost` command imports the package before importing your app module, so a
`.env` loader inside that module is too late for the CLI's configuration defaults. Prepare its
environment before starting the command.

## Temporal SDK Client Environment Configuration

`TemporalClientBuilder` loads connection defaults from the Temporal Python SDK with:

```python
from temporalio.envconfig import ClientConfig

sdk_config = ClientConfig.load_client_connect_config()
```

The returned SDK values are merged into `temporalio.client.Client.connect()` as defaults. This may
provide values for options such as `target_host`, `namespace`, `api_key`, `tls`, `rpc_metadata`, and
`plugins`, depending on the selected SDK profile and environment variables.

### Precedence

Client connection options use the following precedence, from highest to lowest:

1. Explicit arguments passed to `TemporalClientBuilder` or `configure_temporal_client()`
2. Matching values returned by `ClientConfig.load_client_connect_config()`
3. Existing Temporal-boost environment constants and built-in defaults

```python
from temporal_boost.temporal.client import TemporalClientBuilder

builder = TemporalClientBuilder(
    target_host="worker.example.com:7233",
    namespace="production",
)
```

The explicit target host and namespace above override SDK profile values. SDK values that are not
explicitly overridden remain in use.

A standalone builder also accepts additional connection keyword arguments, which override matching
SDK keys:

```python
builder = TemporalClientBuilder(
    rpc_metadata={"x-service": "checkout"},
)

builder.set_kwargs(rpc_metadata={"x-service": "payments"})
```

The final metadata value is `{"x-service": "payments"}`. Do not repeat the same keyword in both the
constructor and `**kwargs`, because Python will report a duplicate argument.

### TLS

SDK profile TLS settings can produce a boolean or a Temporal SDK `TLSConfig`. The builder accepts
both forms:

```python
from temporalio.service import TLSConfig

builder = TemporalClientBuilder(
    tls=TLSConfig(domain="temporal.example.com"),
)
```

Explicit `tls=False` disables TLS, while explicit `tls=True` or a `TLSConfig` overrides the TLS value
in the SDK environment/profile configuration. `None` leaves SDK configuration or the existing
Temporal-boost default available, according to builder precedence.

### Loading and Updating Configuration

SDK environment/profile configuration is loaded when `TemporalClientBuilder` is initialized. It is not
reloaded by `set_target_host()`, `set_namespace()`, `set_tls()`, or `set_kwargs()`. Configure the SDK
environment or profile before constructing the builder. A later `build()` uses the builder's current
explicit and SDK-derived values.

```python
builder = TemporalClientBuilder()
builder.set_target_host("worker.example.com:7233")
builder.set_namespace("production")
client = await builder.build()
```

To change configuration after a run has started or a client has been initialized, stop and clean up
the worker, then construct or configure a new client resource before the next run.

## Temporal Client Configuration

These settings control how workers connect to the Temporal server.
