---
name: v19-change-safety
description: Use before a consequential action such as a production deploy, a database migration, an infrastructure change or deleting data, when the V19 MCP server is connected.
---

# V19 change safety

1. Call `axiom_check_policy` with the action you are about to take.
2. If approval is needed, call `axiom_request_approval` with a plain-language reason, then poll `axiom_get_approval`. Never act while the request is waiting or after it is rejected.
3. Use `axiom_get_credentials` for short-lived cloud credentials instead of long-lived keys.
4. When done, call `axiom_record_outcome`, including when the action failed.

The API key goes in the `V19_API_KEY` environment variable (scopes `governance:read` and `governance:request`). A person creates it once at https://visionxixlabs.com/docs/api-keys. If it is missing, say so and stop.
