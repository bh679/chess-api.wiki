# Wiki Editor — chess-api

You are editing the chess-api wiki. This wiki documents server-side features, API design, database schema, and backend architecture.

> **For feature development sessions**, open from `/Projects/Chess/` — see the Product Engineer CLAUDE.md there.

## Wiki Repositories

- **chess-api Wiki** — this repo (`./`, from https://github.com/bh679/chess-api.wiki.git). Covers server-side features, API design, database schema.
- **Chess Wiki** — `../Wiki/` (from https://github.com/bh679/chess-client.wiki.git). Covers project-wide concerns, client-side features, and the roadmap.

## Conventions

### Breadcrumbs
Every page starts with a breadcrumb trail. The final element is the current page name (unlinked):

    [[Home]] · [[Features]] · Feature Name

### Wiki Links
Use `[[wiki links]]` to connect related pages. Link format: `[[Page-Name]]` (use hyphens for spaces in the filename).

### Committing Changes
After updating any wiki page:

    git pull origin master
    git add -A
    git commit -m "Wiki: <brief description>"
    git push origin master

## Templates

### Feature Documentation Template

When a feature is implemented and merged, document it here. Add it to `Features.md` and create a page:

    [[Home]] · [[Features]] · <Feature Name>

    # Feature: <Name>

    **Status:** Implemented | **Module:** `<primary file(s)>` | **Category:** <category>

    ## Overview

    <1-3 sentence description of what this feature does and why it exists.>

    ## API Endpoints

    | Method | Path | Description |
    |--------|------|-------------|
    | ... | ... | ... |

    ## Database Schema

    <Tables and columns affected by this feature.>

    ## Technical Details

    ### File: `<primary file>`

    <Key functions, patterns, and their purposes.>

    ## Configuration

    <Settings, defaults, and environment variables.>

    ## Integration

    <Which other modules or the client this feature interacts with and how.>

## Key Pages

- `Home.md` — wiki landing page
- `Features.md` — index of all implemented server features
