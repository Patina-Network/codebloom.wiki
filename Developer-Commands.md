> [!NOTE]
> Link to Justfile can be found [here](/tahminator/codebloom/tree/main/Justfile)

# Shared

`just dev` - Will run both the backend and frontend development server at the same time.
`just devd` - Will run both the backend and frontend development server at the same time, but the backend will be in debug mode. See `just backend-dev-debug`.

# Database 

`just migrate` - Will migrate your local database using the credentials provided in `.env`
> [!WARNING]
> There are other commands, such as `just migrate-prod` or `copy-stg`, but they are only used by [@tahminator](/tahminator) in the event of a manual fallback.

# Frontend

`just dev` - Will run both the backend and frontend development server at the same time.

`just frontend-install` - Download any missing frontend dependencies. An alias for `cd js && pnpm i`.

`just frontend-dev` - Will only start the frontend Vite dev server.

`just types-gen` - Regenerate the `schema.ts` file.
> [!WARNING]
> The backend must be running

`just frontend-test` - Run the entire frontend test suite - linters, autoformatters, typechecking, etc

# Backend

`just backend-install` - Builds and installs Spring backend. An alias for `./mvnw install -DskipTests=true`.

`just backend-dev` - Will only start the backend Spring dev server.

`just backend-dev-debug` - Will only start the backend Spring dev server, but will wait for a JVM debugger to attach to port 5005 first.

`just backend-test` - Run Checkstyle and then the full test suite.

# React Email

`just email-dev` - Run the React Email dev server.

`just email-gen` - Will run `email/email.sh` which will build all React Email components into HTML and pass them into the backend's static folder.
> [!WARNING]
> This is mainly used in development.