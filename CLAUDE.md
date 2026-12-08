# CLAUDE.md

This repo holds the GitKraken Insights help center (help.gitkraken.com,
category `gk-insights`). Pages live in `gk-insights/`; Git It Write publishes
them and the GK-WP-HC-Plugin WordPress plugin renders them.

**For any page change, use the `gkhc-docs-authoring` skill** in
`.claude/skills/gkhc-docs-authoring/`. Read its `SKILL.md` first, then
`product/PRODUCT.md` for this help center's sections, metric pages, naming and
conventions. It covers front matter and the nav fields, page types, Markdown
patterns, callouts, Git It Write's rules, the house writing and image standards,
and the `check_pages.py` lint and editorial pass to run before committing.

The skill's shared files are synced from GK-WP-HC-Design and its `standards/`
from gk-docs-automation. Don't edit them here: change them at the source.
