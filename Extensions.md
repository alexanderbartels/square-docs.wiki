## Layouts

Plugins can provide Layouts to be used by pages.

Which Layout is used is defined on a per page a basis. It must be defined in the frontmatter:

```md
// index.md
---
title: A page
layout: page
---

# {title}
a page that uses the `page` Layout.
```

## Output Generator / Adapter Pattern

A plugin should be able to generate files once the main build process is finished. It should receive a manifest of built pages.

e.g.
* generate a apcahe config to rewrite .html file endings, etc.
* write other configs to support different hosting platforms
* ?? Transform already created files - like with the adapter-pattern used by svelte kit. This would be the most powerful way to provide an extension mechanism

