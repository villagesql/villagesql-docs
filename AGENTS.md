---
noindex: true
---

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Mintlify documentation

## Development Commands

- `mint dev` - Start local development server at http://localhost:3000
- `mint update` - Update Mintlify CLI to latest version (run if dev environment isn't working)

## Architecture

This is a Mintlify documentation site:

- **Configuration**: `docs.json` holds the navigation, one menu per language, the theme, colors, logo, and redirects.
- **Content**: English pages live under `en/`, except the home page `index.mdx`. Translations live under `ja/`, `ko/`, `zh/`, and `pt-BR/` with the same paths. `snippets/` holds shared content, and `scripts/` holds the generators and release tools.
- **Navigation**: six tabs: Overview, Extensions, Server, Reference, Guides, and Resources.
- **Deployment**: auto-deploys to production when a change merges to `main`.

[VERSIONING.md](./VERSIONING.md) explains which pages are shared by every release and which have a copy per server and release.

## Working relationship
- You can push back on ideas-this can lead to better documentation. Cite sources and explain your reasoning when you do so
- When a fact is unclear, check the source or a live server; ask only when neither settles it
- NEVER lie, guess, or make up anything

## Project context
- Format: MDX files with YAML frontmatter
- Config: docs.json for navigation, theme, settings
- Components: Mintlify components

## VillageSQL-Specific Information

### Server Binary and Commands
- **Server binary**: VillageSQL uses the standard MySQL server binary `mysqld` (NOT `villagesql-server`)
- **Starting the server**: Use `mysqld` or `mysqld_safe &` for production with auto-restart
- **Client connection**: Use standard MySQL client: `mysql -u root -p`
- **Default port**: 3306 (standard MySQL port)

### Extension System
VillageSQL's key differentiator is its extension framework. When documenting extensions:

- **Installation syntax**: `INSTALL EXTENSION extension_name;`
- **Verification**: `SELECT * FROM INFORMATION_SCHEMA.EXTENSIONS;` lists all installed extensions
- **Built-in extensions**: Which extensions each install method ships is decided in villagesql-server: `villagesql/dev_server/bundled_extensions.txt` for the install script and the release tarball, `docker/server/Dockerfile` for the Docker image, and `villagesql/CMakeLists.txt` for the example extensions. Read them there; do not copy the list.
- **Example extensions**:
  - `vsql_complex`: Complex number data types
  - `vsql_simple`: Minimal demonstration extension
  - `vsql_uuid`: UUID generation and validation ([repo](https://github.com/villagesql/vsql-uuid))
  - `vsql_crypto`: Cryptographic functions ([repo](https://github.com/villagesql/vsql-crypto))
  - `vsql_network_address`: IPv4, IPv6, and MAC address types ([repo](https://github.com/villagesql/vsql-network-address))
  - `vsql_ai`: AI prompting via SQL ([repo](https://github.com/villagesql/vsql-ai))

### Installation Methods
The install script, Docker, a release tarball, or a source build. The install pages under `en/` own the steps.

### Key URLs
- Installation: https://villagesql.com/install
- Documentation: https://villagesql.com/docs
- GitHub: https://github.com/villagesql/villagesql-server
- Discord: https://discord.gg/KSr6whd3Fr

## Content strategy
- Document just enough for user success - not too much, not too little
- Prioritize accuracy and usability
- Make content evergreen when possible
- Search for existing content before adding anything new. Avoid duplication unless it is done for a strategic reason
- Check existing patterns for consistency
- Start by making the smallest reasonable changes

## docs.json

- Refer to the [docs.json schema](https://mintlify.com/docs.json) when building the docs.json file and site navigation

## Extension pages

Each extension has one body in `snippets/extensions/<slug>.mdx` and one page
at `en/extensions/<slug>.mdx`. The pages are generated: edit the body, or the
title and See also list in `scripts/extension-pages.json`, then run
`scripts/gen-extension-pages.py`.

Two Mintlify constraints put the See also list in the generated page instead of
the shared body, and both were measured:

- An `.mdx` snippet does not receive properties. `{props.x}` inside one yields
  an empty string, so a link built from it renders as `href=""`. Only `.jsx`
  snippets take properties.
- A relative link such as `../install` renders correctly, but
  `mint broken-links` reads the snippet on its own and exits 1. That check
  gates CI. Relative links in ordinary pages are unaffected.

## Frontmatter requirements for pages
- title: Clear, descriptive page title
- description: Concise summary for SEO/navigation

## Writing standards
- Second-person voice ("you")
- Prerequisites at start of procedural content
- Test all code examples before publishing
- Match style and formatting of existing pages
- Include both basic and advanced use cases
- Language tags on all code blocks
- Alt text on all images
- Relative paths for internal links

## Versioning workflow
- See [VERSIONING.md](./VERSIONING.md) for the complete versioning policy
- A change in the released software, or a fix to wrong text, edits the shared page or the stable server page
- A change that exists only on `main` edits the dev server page (such as `en/8.4/dev/`), or adds a `Changed in <next>-dev` note to the shared page
- When cutting a release, follow the process in VERSIONING.md

## Git workflow
- NEVER use --no-verify when committing
- Ask how to handle uncommitted changes before starting
- Create a new branch when no clear branch exists for changes
- Commit frequently throughout development
- NEVER skip or disable pre-commit hooks

## Do not
- Skip frontmatter on any MDX file
- Use absolute URLs for internal links
- Include untested code examples
- Make assumptions - check the source or a live server first

## Common mistakes
- Do not apply MySQL UDF concepts (`SONAME`, `mysql.func`, `information_schema.routines`) to VEF — they don't apply
- Do not document `villagesql.*` internal tables — they are restricted from user threads (Error 3554)
