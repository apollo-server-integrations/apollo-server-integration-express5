---
'@as-integrations/express5': major
---

This package now requires Apollo Server v6 and Node.js v22.18 or later. Like Apollo Server, it is supported only on versions of Node.js in Active or Maintenance LTS, and a minor release may drop support for a Node.js major version once it reaches end-of-life. Stay on v1 of this package to use Apollo Server v4 or v5.

This package supports the new Apollo Server v6 `AbortSignal` feature: GraphQL execution can stop early if the HTTP client disconnects.
