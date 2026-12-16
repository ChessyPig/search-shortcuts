# Search engine shortcuts

A small static website that lets Edge for Android offer Qwant, Mojeek or Ecosia
as its default search engine. Each engine page links an OpenSearch descriptor
(`public/*.xml`); visiting the page once makes Edge list that engine.

Served at https://search.rosemallow.uk by Cloudflare Pages (project
`search-shortcuts`): output directory `public`, no build command. Every push
to `main` redeploys. `public/_headers` gives the `.xml` files the OpenSearch
content type.
