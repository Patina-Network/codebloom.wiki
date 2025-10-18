# Dev Commands

`just dev` - Will run both the backend and frontend development server at the same time.

`just frontend-install` - Download any missing frontend dependencies. An alias for `cd js && pnpm i`.

`just frontend-dev` - Will only startup the frontend Vite dev server.

`just types-gen` - Regenerate the `schema.ts` file.
> [!NOTE]
> The backend must be running

`just frontend-test` - Run the entire frontend test suite - linters, autoformatters, typechecking, etc

# Types

## `schema.ts`

We use `openapi-typescript` to introspect the backend's OpenAPI schema endpoint, which will then convert everything into TypeScript and save into a `schema.ts` file. This file is saved at `js/src/lib/api/types/autogen/schema.ts`. 

We have two main use-cases for the schema file:
  1. We have a helper method called `ApiURL` (read about [here](#apiurl)) which helps us maintain full type-safety when passing data between the frontend & backend and vice versa.
  2. All enums sent from the backend are converted into `TypeScript` enums, which allow us to programmatically define behaviors based on the enums. 
 
## ApiURL

You can view the implementation of `ApiURL` [here](https://github.com/tahminator/codebloom/blob/main/js/src/lib/api/common/apiURL.ts).

`ApiURL` is a custom utility class designed to enforce type-safe requests when the frontend is sending/receiving data to/from the backend. It integrates directly with the generated `schema.ts` (read more about `schema.ts` [here](#schemats)) file to ensure every `fetch` request — its method, parameters, body, and response — is validated at compile time.

### Intent and Usage

`ApiURL` serves as the single entry point for building strongly-typed requests.  
It provides the following core methods and behaviors:

- **`ApiURL.create(path, options)`** — Static factory method to create `ApiURL`.that validates the provided path, method, and optionally path/query parameters.
  - `path` - Must be a valid endpoint path.
    > **Note**: URLs with dynamic paths are still supported.

- **`.url`** — Accessor that returns the Web API `URL` object after substituting path and query parameters.
  This can be passed directly into `fetch()`.

- **`.method`** — Accessor returns the validated HTTP method (e.g., `"GET"`, `"POST"`) to use in `fetch`.  
  Only allows valid methods defined in the backend OpenAPI schema.

- **`.req(body)`** — Function that serializes and validates a request body (at compile-time) according to the backend’s expected type definition.  
  Under the hood, `.req` calls `JSON.stringify` for you. As such, it returns a `string` for use as `fetch`'s `body`.

- **`.res(response)`** — Function that validates a JSON response against the expected type.  
  Adds 0 runtime overhead - it’s purely a compile-time safety check.
  > [!NOTE]
  > T `.res` will always utilize the `200` response. This is because Codebloom uses a custom `ApiResponder` type that will always return something. Read more about how it's implemented in the backend [here](Backend-Technical-Docs#apiresponder) or the frontend [here](#unknownapiresponse).

### POST request example

```ts
const { url, method, req, res } = ApiURL.create("/api/admin/user/admin/toggle", {
  method: "POST",
});

const response = await fetch(url, {
  method,
  headers: { "Content-Type": "application/json" },
  body: req({ id: userId, toggleTo }),
});

const json = res(await response.json());

return json;
```

### Dynamic path example
```ts
  const { url, method, res } = ApiURL.create(
    "/api/leetcode/submission/{submissionId}",
    {
      method: "GET",
      params: {
        submissionId,
      },
    },
  );
  const response = await fetch(url, {
    method,
  });

  const json = res(await response.json());

  return json;
```
