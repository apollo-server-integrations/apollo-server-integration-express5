# @as-integrations/express5

## 2.0.0

### Major Changes

- [#55](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/55) [`30517c3`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/30517c331db3e0707c8d565994852f5112e2342c) Thanks [@glasser](https://github.com/glasser)! - This package now requires Apollo Server v6 and Node.js v22.18 or later. Like Apollo Server, it is supported only on versions of Node.js in Active or Maintenance LTS, and a minor release may drop support for a Node.js major version once it reaches end-of-life. Stay on v1 of this package to use Apollo Server v4 or v5.
  
  This package supports the new Apollo Server v6 `AbortSignal` feature: GraphQL execution can stop early if the HTTP client disconnects.

### Patch Changes

- [#65](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/65) [`d334e21`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/d334e210359ddb2355f5e96e4c56fd14f5a01f5b) Thanks [@glasser](https://github.com/glasser)! - The `@apollo/server` peer dependency range is now `^6.0.0`, matching the Apollo Server 6 release.

- [#35](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/35) [`ea119c3`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/ea119c33772f21e4377c6ef835413629c67b35ec) Thanks [@chdanielmueller](https://github.com/chdanielmueller)! - The middleware function is now a named function, for improved stack traces and other observability.

- [#60](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/60) [`bb42e31`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/bb42e31f7174ab5983defdd97491852e8cbc7fd5) Thanks [@glasser](https://github.com/glasser)! - Upgrade development dependencies, including the Express and `@types/express` versions the package is tested against.

## 2.0.0-alpha.3

### Patch Changes

- [#35](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/35) [`ea119c3`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/ea119c33772f21e4377c6ef835413629c67b35ec) Thanks [@chdanielmueller](https://github.com/chdanielmueller)! - The middleware function is now a named function, for improved stack traces and other observability.

- [#60](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/60) [`bb42e31`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/bb42e31f7174ab5983defdd97491852e8cbc7fd5) Thanks [@glasser](https://github.com/glasser)! - Upgrade development dependencies, including the Express and `@types/express` versions the package is tested against.

## 2.0.0-alpha.2

### Major Changes

- [#55](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/55) [`30517c3`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/30517c331db3e0707c8d565994852f5112e2342c) Thanks [@glasser](https://github.com/glasser)! - This package now requires Apollo Server v6 and Node.js v22.18 or later. Like Apollo Server, it is supported only on versions of Node.js in Active or Maintenance LTS, and a minor release may drop support for a Node.js major version once it reaches end-of-life. Stay on v1 of this package to use Apollo Server v4 or v5.
  
  This package supports the new Apollo Server v6 `AbortSignal` feature: GraphQL execution can stop early if the HTTP client disconnects.

## 1.1.2

### Patch Changes

- [#29](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/29) [`8217d87`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/8217d87f3b36c2f13d4b0e9d385994bb2ce6a84b) Thanks [@glasser](https://github.com/glasser)! - Allow both v4 and v5 of `@apollo/server` as a peer dependency (but not the RC supported by v1.1.1).

## 1.1.1

### Patch Changes

- [#27](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/27) [`3416827`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/34168270177562aa72870f9e7529904f45b62aac) Thanks [@glasser](https://github.com/glasser)! - Allow `@apollo/server@5.0.0-rc.0` as a peer dependency.

## 1.1.0

### Minor Changes

- [#17](https://github.com/apollo-server-integrations/apollo-server-integration-express5/pull/17) [`94ea6bc`](https://github.com/apollo-server-integrations/apollo-server-integration-express5/commit/94ea6bc12aa20c583da15f440d3059ecd3c946a1) Thanks [@glasser](https://github.com/glasser)! - The package is now built for both CJS and ESM, instead of only for CJS; this is the same build approach taken by `@apollo/server`. This provides better compatibility with ESM-based build systems.

## 1.0.0

### Major Changes

Initial release.

Based on `@apollo/server/express4`, updated for Express v5.

The check to see if you forgot to install the JSON body parser now works with `body-parser` v2 (and thus `express.json()` in Express v5) as well as with the older version.

The middleware is now written as an async function, as supported in Express v5.
