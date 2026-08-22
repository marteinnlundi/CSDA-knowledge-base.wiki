# Contribution Guide

## Adding or editing a page
1. Pick the right section folder (`Linux/`, `Tools/`, `Concepts/`, etc.).
2. Use the entry format in **[Conventions](Getting-Started/Conventions)**.
3. Add a link to your page in **`_Sidebar.md`** so it's reachable.
4. Scrub identifying data before committing.

## Copy-paste template
```markdown
### command-name

\`\`\`text
command <placeholder> [options]
\`\`\`

**What it does:** ...
**Security use:** ...
**Detection / defence:** ... (optional)
```

## Note on GitHub wikis and folders
GitHub renders this folder layout, but wiki page **URLs are driven by the sidebar links**,
so keep every page listed in `_Sidebar.md`. If two pages ever collide by name, either rename
one or flatten it to a prefixed name (e.g. `Linux-Networking`). Keep folder names stable.

## Quality bar
- Verify a command before documenting it. AI and search are fine as a tutor — don't trust
  them blindly, confirm behaviour yourself.
- One command = one clear purpose. Split multi-purpose notes.
