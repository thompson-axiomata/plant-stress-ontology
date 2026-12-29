## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Plant Stress Ontology · Independent study guide

[Explore Plant Stress Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#pso-official) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/pso/) · [Publisher resource](https://obofoundry.org/ontology/pso.html)

2026-01-08 · Planteome. Release OWL, including its merged imports. [Publisher download](https://raw.githubusercontent.com/Planteome/plant-stress-ontology/ff2f6d986f18b0fb19522a497e39cd8a83d0d9ec/pso.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Plant Stress Ontology (PSO) architecture: top level, reused ontologies, plant stress"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/plant-stress-ontology/"><img src="https://raw.githubusercontent.com/thompson-axiomata/plant-stress-ontology/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Plant Stress Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/plant-stress-ontology/) · 754 classes, 4 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/pso.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/pso> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/pso/> |
| **License** | [CC BY 4.0](https://obofoundry.org/ontology/pso.html) |

Separate the stress a plant meets from the way it responds. Covers biotic and abiotic stresses.

```mermaid
flowchart LR
    A["Drought"] -->|"stresses"| B["Maize plant"]
    B -->|"responds with"| C["Leaf rolling"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [Planteome/plant-stress-ontology](https://github.com/Planteome/plant-stress-ontology) at [`ff2f6d986f`](https://github.com/Planteome/plant-stress-ontology/commit/ff2f6d986f18b0fb19522a497e39cd8a83d0d9ec). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/plant-stress-ontology/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=plant-stress-ontology">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=plant-stress-ontology">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=plant-stress-ontology">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=plant-stress-ontology">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=plant-stress-ontology">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=plant-stress-ontology">Book a call</a></p>

---

[![DOI](https://zenodo.org/badge/65238722.svg)](https://zenodo.org/doi/10.5281/zenodo.13138535)
# Plant Stress Ontology

Description: One of the [Planteome](https://planteome.org/) suite of ontologies for plants. The PSO describes biotic and abiotic plant stresses.

More information can be found at http://obofoundry.org/ontology/pso

## Versions

### Stable release versions

The latest version of the ontology can always be found at:

http://purl.obolibrary.org/obo/pso.owl

[OBO Dashboard- PSO](http://dashboard.obofoundry.org/dashboard/pso/dashboard.html)

### Editors' version

Editors of this ontology should use the edit version: [src/ontology/pso-edit.owl](src/ontology/pso-edit.owl)

## Contact

Please use this GitHub repository's [Issue tracker](https://github.com/Planteome/plant-stress-ontology/issues) to request new terms/classes or to report errors or specific concerns related to the ontology.

## Acknowledgements

This ontology repository was created using the [Ontology Development Kit (ODK)](https://github.com/INCATools/ontology-development-kit).
