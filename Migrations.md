# Commands

To migrate your local database using your root `.env`, you can simply run:

```bash
just migrate
```

# Versioned Migrations

> [!NOTE]
> Versioned migrations are applied to all databases

## Explanation

- Versioned migrations will only run once.
- You can use these migrations to define tables, schemas, columns (otherwise known as DDL) OR define insertions/updates/deletes of certain columns (otherwise known as DML).
    > [!NOTE]
    > If you need to generate mock data, please look at the docs on [repeatable migrations](#Repeatable-Migrations).

## Naming Scheme

### Requirements

1. Version numbers must be sequential and unique
1. Double underscores (__) separate the version from the description
1. Use underscores (_) instead of spaces in descriptions
1. Files must have `.sql` (or `.SQL`) extension

### Examples

```txt
V0005__Add_user_table.SQL
V0642__Insert_new_tag_enums.SQL
V9999__Delete_user_table.SQL
```

# Repeatable Migrations

> [!NOTE]
> Repeatable migrations are only applied to local & CI databases. <br />
> Repeatable migrations are **NOT** applied to the production & staging database.

We don't enforce a direct 

