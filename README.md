### Authoring MCP Suite

A modular set of [Model Context Protocol](https://modelcontextprotocol.io/) servers, agent skills, and semantic publishing tools for researching and writing from a personal library.

#### Portal & Skills

| Repository | Role |
| :--- | :--- |
| [authoring-ops-mcp](https://github.com/jmajerus/authoring-ops-mcp) | Front door to the suite: server directory, health checks, and skill discovery |
| [authoring-skills](https://github.com/jmajerus/authoring-skills) | Agent skills for cited articles, source surveys, quote harvests, and draft checks |

#### Library, Taxonomy & Provenance Servers

| Repository | Role |
| :--- | :--- |
| [holdings-mcp](https://github.com/jmajerus/holdings-mcp) | Unified work lookup across media ("what do I have, and in what form?") |
| [corpus-mcp](https://github.com/jmajerus/corpus-mcp) | Search, read, and cite books in a Calibre library |
| [papers-mcp](https://github.com/jmajerus/papers-mcp) | Search, read, and cite scholarly papers in Zotero |
| [quote-mcp](https://github.com/jmajerus/quote-mcp) | Searchable quotation library with semantic tagging |
| [terminology-mcp](https://github.com/jmajerus/terminology-mcp) | Master taxonomy server (schemes, concept sets, and shared changelog) |
| [provenance-mcp](https://github.com/jmajerus/provenance-mcp) | Shared AI provenance service: stamps, client identification, and credit rules |

#### IASP (Informative Authoring Semantics Profile)

| Repository | Role |
| :--- | :--- |
| [iasp](https://github.com/jmajerus/iasp) | Core specification for compositional authoring semantics |
| [iasp-mcp](https://github.com/jmajerus/iasp-mcp) | Authoring intent vocabulary, Markdown validation, and Pandoc/Ghost rendering |
| [iasp-build](https://github.com/jmajerus/iasp-build) | Pandoc manuscript builder (Lua filters, LaTeX templates, stylesheets) |

---

### Related Projects & Papers

* **Semantic Web & Learning:** [id-linkcite](https://github.com/jmajerus/id-linkcite) (persistent RDF/SKOS identifiers at `id.linkcite.org`) · [concept-clusters](https://github.com/jmajerus/concept-clusters) (concept-mapping puzzle game backed by `terminology-mcp`)
* **Position Papers:** [write-domain-scoping](https://github.com/jmajerus/write-domain-scoping) · [tool-catalog-binding](https://github.com/jmajerus/tool-catalog-binding) · [smart-home-safety-framework](https://github.com/jmajerus/smart-home-safety-framework)
