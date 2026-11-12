<h1><span>API Reference</span></h1><h2><span>1. Overview</span></h2><p><span>Nestify Backend exposes a REST API built with FastAPI.</span></p><p><span>The API is versioned under:</span></p><pre><code><span>/api/v1</span></code></pre><p><span>The API supports the consumer-facing and operational workflows required by Nestify, including property management, address plates, manufacturing, dispatch, installation, authentication, and listings.</span></p><p><span>The API is organized into domain-specific routers rather than one large endpoint module.</span></p><h2><span>2. API discovery</span></h2><p><span>FastAPI provides interactive API documentation.</span></p><p><span>When enabled at the default application configuration, the following routes are available:</span></p>
URL | Purpose
-- | --
/docs | Interactive Swagger UI
/redoc | ReDoc API documentation
/openapi.json | OpenAPI schema

<div><hr></div><p><em><span>This reference documents the registered API domains and selected verified operations. For a complete and current endpoint catalogue, use the generated OpenAPI documentation from the running backend.</span></em></p>