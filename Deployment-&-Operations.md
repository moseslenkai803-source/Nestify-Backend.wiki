<h1><span>Deployment &amp; Operations</span></h1><h2><span>1. Overview</span></h2><p><span>Nestify Backend is configured for deployment using Render.</span></p><p><span>The deployment architecture separates the HTTP API from background email processing while using managed PostgreSQL and Redis services.</span></p><p><span>The principal services are:</span></p><ul><li><p><span>API web service.</span></p></li><li><p><span>Email outbox worker.</span></p></li><li><p><span>PostgreSQL database.</span></p></li><li><p><span>Redis key-value store.</span></p></li></ul><p><span>The deployment configuration is maintained in:</span></p><pre><code><span>render.yaml</span></code></pre><h2><span>2. Deployment architecture</span></h2><pre><code><span>                 Frontend applications
                          |
                          v
                    HTTPS requests
                          |
                          v
                    Nestify API
                          |
              +-----------+-----------+
              |                       |
              v                       v
         PostgreSQL                 Redis
              ^
              |
              |
       Email outbox worker
              |
              v
          SMTP provider</span></code></pre><p><span>The API handles synchronous HTTP requests.</span></p><p><span>The email worker processes queued email deliveries independently of API request handling.</span></p><p><span>Both services use shared application configuration and connect to the managed infrastructure services.</span></p><h2><span>3. Render services</span></h2><p><span>The current Render configuration defines the following services.</span></p>
Service | Type | Responsibility
-- | -- | --
nestify-api | Web service | FastAPI application
nestify-email-worker | Background worker | Email outbox processing
nestify | PostgreSQL | Persistent application database
nestify-rate-limit | Key Value | Redis-compatible rate-limit storage

<div><hr></div><p><em><span>This page documents the current deployment configuration and the operational checks required for a controlled rollout. Successful production operation must be verified in the deployed environment.</span></em></p>