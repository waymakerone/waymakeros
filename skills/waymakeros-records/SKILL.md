---
name: waymakeros-records
description: >-
  Give a workspace's team brain a schema without anyone writing SQL by hand: the records a team
  keeps (accounts, people, deals, invoices, anything) as tables in the workspace's database, each
  with a folder in the team brain. Use before proposing tables or record types for a workspace,
  before adding a record-types declaration to a Solution's repository, and when a person asks for
  a CRM. Trigger phrases: "set up a CRM", "track our customers", "add record types", "records in
  the team brain", "propose a schema", "waymaker/record-types.json", "headless records".
---

# Records in the team brain

A **record type** is a table in the workspace's records database plus a folder for each row in
the team brain (`records/<type>/<name>/brief.md`). People and agents read the folder; the row is
the truth for its fields. This page is the order to do things in, and the rules the server will
hold you to.

## Before you start

1. A person turns on the workspace's **team brain** and **adds records** to the workspace, in
   Commander. An agent cannot do either: they are a person's decisions (one starts a monthly
   minimum on the workspace's Solution).
2. If either is missing, `host_schema_propose` answers "This workspace has no records database
   yet." Tell the person; do not try another route.

## Two ways to give it a schema

| The workspace's Solution… | Do this |
|---|---|
| has no repository for its database (most teams) | **Propose** it: `host_schema_propose` with `workspace_id`, `migration_sql`, `record_types` and a one-line `summary`. Nothing runs. The workspace's creator or an admin reads it in Commander in plain words (what it tracks, each field, who can edit it, what changes) and approves it. |
| keeps its migrations in a repository | Add the migration to the repository **and** `waymaker/record-types.json` (the same `record_types` list). The next release plan shows a `record_types` step after the migrations; a person applies it. |

Proposing is not applying. Say so to the person: "I've proposed it; approve it in Commander
(the records part of the team brain section)."

## Rules the server holds you to

- **Every table has `updated_at` (and `updated_by`).** A record type on a table without
  `updated_at` is refused: it is how a stale write is caught.
- **Every column a record type names must exist**, or be made by the same SQL: the naming
  column, the member and admin columns, the matcher columns, the parent column.
- **A column is for members or for admins, not both.** Columns in neither are not editable from
  the brain at all.
- **The system keeps some columns.** The key, `id`, `organization_id`, `created_at`, `created_by`,
  `updated_at` and `updated_by` stay on every table but are never member or admin columns: a type
  that lists one is refused.
- **Matchers:** `email` columns match people by email address, `domain` columns match
  organisations by web domain. One of each, on the table that holds them, is enough.
- **Parents first.** A type with `parent_type_key` (people belong to an account) needs its
  parent declared in the same list or already.
- **Never drop, rename, empty or retype** a declared table, or a column its folders depend on.
  A proposal that would orphan record folders is refused with the count. In a release, a person
  can accept exactly that count; the folders are kept and shown as detached.
  A release migration that deletes or updates rows of a declared table is not refused, but the
  plan warns with the number of folders linked to it: a folder whose row is deleted points at nothing.
- **A proposal only adds:** tables, fields, indexes and starting rows. Anything else (a grant, a
  function, a `DO` block, turning off row level security) is refused; a person makes it in Host.
- **A records database that gets its migrations from a repository is refused** (409): change its schema in the
  repository and release it. The headless builder is for records databases without one.
- **A proposal goes stale** if the database or the record types change before it is approved.
  Propose again; do not ask the person to force it.
- Plain lower-case names (`opportunity`, `next_step`), the `public` schema, one statement per
  change. SQL the reader cannot follow is refused, not guessed at.

## The CRM template

Use this when a person asks for a CRM, unless they describe something else. A person and an
account are the only parties. **There is no Lead table:** a lead is a person at an early
`lifecycle_stage`, which is a query, not a row. Stages are a seeded lookup table, not an enum, so
a team renames or adds one without a migration. Money is integer cents with its currency.
Nothing is hard-deleted (`deleted_at`).

Propose it as it is, then change it with the person: add a stage, a field, a type.

`migration_sql`:

```sql
CREATE TABLE account (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name text NOT NULL,
  domain text,
  account_type text NOT NULL DEFAULT 'prospect',
  parent_account_id uuid REFERENCES account (id),
  owner_id text,
  currency char(3) NOT NULL DEFAULT 'AUD',
  deleted_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  updated_by text
);
CREATE UNIQUE INDEX account_domain_unique ON account (lower(domain)) WHERE domain IS NOT NULL AND deleted_at IS NULL;

CREATE TABLE person (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  full_name text NOT NULL,
  email text,
  phone text,
  title text,
  account_id uuid REFERENCES account (id),
  lifecycle_stage text NOT NULL DEFAULT 'subscriber',
  source text,
  owner_id text,
  deleted_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  updated_by text
);
CREATE INDEX person_email ON person (lower(email));

CREATE TABLE opportunity_stage (
  key text PRIMARY KEY,
  label text NOT NULL,
  position integer NOT NULL,
  is_closed boolean NOT NULL DEFAULT false,
  is_won boolean NOT NULL DEFAULT false,
  updated_at timestamptz NOT NULL DEFAULT now(),
  updated_by text
);
INSERT INTO opportunity_stage (key, label, position, is_closed, is_won) VALUES
  ('qualify', 'Qualify', 1, false, false),
  ('discover', 'Discover', 2, false, false),
  ('offer', 'Offer', 3, false, false),
  ('negotiate', 'Negotiate', 4, false, false),
  ('won', 'Won', 5, true, true),
  ('lost', 'Lost', 6, true, false);

CREATE TABLE opportunity (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  account_id uuid NOT NULL REFERENCES account (id),
  primary_person_id uuid REFERENCES person (id),
  name text NOT NULL,
  stage text NOT NULL DEFAULT 'qualify' REFERENCES opportunity_stage (key),
  amount_cents bigint CHECK (amount_cents >= 0),
  currency char(3) NOT NULL DEFAULT 'AUD',
  owner_id text,
  expected_close_date date,
  next_step text,
  deleted_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  updated_by text
);

CREATE TABLE opportunity_stage_transition (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  opportunity_id uuid NOT NULL REFERENCES opportunity (id),
  from_stage text REFERENCES opportunity_stage (key),
  to_stage text NOT NULL REFERENCES opportunity_stage (key),
  changed_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  updated_by text
);
```

`record_types` (the `layout` is the starting text of each record's `brief.md`, after its
member-editable fields):

```json
[
  {
    "type_key": "accounts",
    "label": "Accounts",
    "table_name": "account",
    "naming_column": "name",
    "member_columns": [
      "account_type",
      "owner_id"
    ],
    "admin_columns": [
      "currency"
    ],
    "matchers": {
      "domain": [
        "domain"
      ]
    },
    "layout": "## What they need\n\n## Who we know there\n"
  },
  {
    "type_key": "people",
    "label": "People",
    "table_name": "person",
    "naming_column": "full_name",
    "member_columns": [
      "phone",
      "title",
      "lifecycle_stage",
      "owner_id"
    ],
    "admin_columns": [],
    "matchers": {
      "email": [
        "email"
      ]
    },
    "parent_type_key": "accounts",
    "parent_column": "account_id",
    "move_on_link": true,
    "layout": "## How we met\n\n## Notes\n"
  },
  {
    "type_key": "opportunities",
    "label": "Opportunities",
    "table_name": "opportunity",
    "naming_column": "name",
    "member_columns": [
      "stage",
      "amount_cents",
      "owner_id",
      "expected_close_date",
      "next_step"
    ],
    "admin_columns": [
      "currency"
    ],
    "parent_type_key": "accounts",
    "parent_column": "account_id",
    "layout": "## Why they would buy\n\n## What is in the way\n"
  }
]
```

## Anything else

Describe it the same way: a table per kind of thing, `id`, a naming column, `updated_at` and
`updated_by`, then a record type that says which column names each folder, which columns members
and admins may edit, and how it matches people or organisations. Invoices, properties, cases,
students and parts all work like accounts and people do.
