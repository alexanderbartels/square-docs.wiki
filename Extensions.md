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
