# Configuration

Temporal-boost uses environment variables and Temporal SDK environment profiles for client configuration.

## Configuration priority

Temporal client connection options are resolved in this order, from highest to lowest priority:

1. Explicit arguments passed to `TemporalClientBuilder`, `BoostApp`, or `TemporalBoostWorker`
2. Values loaded by `ClientConfig.load_client_connect_config()`
3. Temporal-boost defaults from `temporal_boost.temporal.config`

For example:

```python
from temporal_boost.temporal.client import TemporalClientBuilder

builder = TemporalClientBuilder(
    target_host="explicit.example.com:7233",
)
client = await builder.build()
```

This explicitly supplied target host takes precedence over the SDK environment/profile value.

## Temporal SDK environment configuration

Temporal-boost loads connection configuration using:

```python
from temporalio.envconfig import ClientConfig

env_config = ClientConfig.load_client_connect_config()
```

The returned values are used as defaults for supported `temporalio.client.Client.connect()` options. This includes values such as:

- `target_host`
- `namespace`
- `api_key`
- `tls`, including TLS configuration objects
- `rpc_metadata`
- `plugins`

Additional keyword arguments passed to `TemporalClientBuilder` override values from the SDK environment configuration.

## TLS configuration

The `tls` builder argument accepts both a boolean and a Temporal SDK `TLSConfig`:

```python
from temporalio.service import TLSConfig

builder = TemporalClientBuilder(
    tls=TLSConfig(domain="temporal.example.com"),
)
```

If `tls` is omitted, the SDK environment/profile configuration is used before the Temporal-boost `TEMPORAL_TLS` default.

## Legacy Temporal-boost variables

Temporal-boost continues to support its existing environment variables:

- `TEMPORAL_TARGET_HOST`
- `TEMPORAL_NAMESPACE`
- `TEMPORAL_API_KEY`
- `TEMPORAL_IDENTITY`
- `TEMPORAL_TLS`
- `TEMPORAL_USE_PYDANTIC_DATA_CONVERTER`

Temporal SDK environment/profile configuration has priority over these legacy defaults. Explicit builder arguments have priority over both.

For Temporal SDK configuration files and profile-specific settings, configure the SDK through its standard environment configuration API or `TEMPORAL_CONFIG_FILE`.
