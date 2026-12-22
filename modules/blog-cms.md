# Blog and CMS posts

> **Optional module.** Use it if the assistant writes or edits posts through a CMS API (Ghost in the examples). Delete it otherwise.

> Applies to any post published or saved as a draft on a managed blog instance (Ghost or similar),
> whether Claude writes it from scratch or pushes/edits it through the Admin API.

A post must never stay without:

1. **A feature image** — never push or publish a post without a cover image.
2. **The meta fields filled** — `meta_title` and `meta_description`, plus the social cards
   (`og_title`/`og_description`, `twitter_title`/`twitter_description`) at least as text. The social
   *images* may stay empty (the CMS falls back to the feature image); titles and descriptions must be
   written, never left `null`.

If they were not provided, write them from the real content of the article (no generic placeholder)
before considering the task done — do not wait to be asked. Always create as **draft**; publishing or
deleting a post requires explicit approval. Re-read the post through the API after creation
(status, meta, tags) and give the editing link.
