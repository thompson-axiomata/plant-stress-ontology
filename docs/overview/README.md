# Plant Stress Ontology (PSO) at a glance

![Plant Stress Ontology (PSO) overview: Top level; Reused ontologies; Plant stress](overview.svg)

Drawn from PSO in this repository. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Continuants (10), Occurrents (2) |
| Reused ontologies | NCBI Taxonomy (3,917), Plant Ontology (200), Gene Ontology (6) |
| Plant stress | Maize (120), Potato (77), Soybean (70), Rice (66), Grape (63), Bean (63), Wheat (53), Damage by animals (86) |

## Relationships on the map

- Maize → `disease has infectious agent` → NCBI Taxonomy
- Grape → `disease has infectious agent` → NCBI Taxonomy
- Maize → `disease causes dysfunction of` → Plant Ontology
- Potato → `disease has infectious agent` → NCBI Taxonomy
- Damage by animals → `damage has biotic causal agent` → NCBI Taxonomy
- Potato → `disease causes dysfunction of` → Plant Ontology
- Soybean → `disease causes dysfunction of` → Plant Ontology
- Damage by animals → `damage causes dysfunction of` → Plant Ontology

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
