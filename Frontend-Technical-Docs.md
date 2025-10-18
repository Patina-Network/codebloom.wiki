# Type generation

## `openapi-typscript`

We use `openapi-typescript` to introspect the backend's OpenAPI schema endpoint, which will then convert everything into TypeScript and save into a `schema.ts` file. This file is saved at `js/src/lib/api/types/autogen/schema.ts`. 

We have two main use-cases for the schema file:
  1. We have a helper method called `ApiURL` ([read about here](#apiurl)) which helps us maintain full type-safety when passing data between the frontend & backend and vice versa.
  2. All enums sent from the backend are converted into `TypeScript` enums, which allow us to programmatically define behaviors based on the enums. 

https://github.com/tahminator/codebloom/blob/8a41e58ebef7143ff99b979a6a36be5264e13ba6/js/src/lib/api/common/apiURL.ts#L4-L9

 