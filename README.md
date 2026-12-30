## Relation Ontology · Independent study guide

[Explore Relation Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#relation-ontology) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/ro/) · [Publisher resource](https://github.com/oborel/obo-relations) · [Official documentation](https://oborel.github.io/obo-relations/)

v2026-09-04 · 2026-09-07 · OBO Relations. Search the properties to inspect relation declarations and their domain and range. [Publisher download](https://raw.githubusercontent.com/oborel/obo-relations/v2026-09-04/ro.owl) Search the index by name or identifier. WebVOWL displays one neighborhood at a time.

RO supplies relations for biological modeling. Check the domain and range before using a relation between two entities.

```mermaid
flowchart LR
    A["Cell"] -->|"part of"| B["Tissue"]
    B -->|"part of"| C["Organ"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This personal fork follows [oborel/obo-relations](https://github.com/oborel/obo-relations) at [`00baebc0ed`](https://github.com/oborel/obo-relations/commit/00baebc0ed7088d0b1e86f997f5d509fee048193). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

---

[![DOI](https://zenodo.org/badge/13996/oborel/obo-relations.svg)](https://zenodo.org/badge/latestdoi/13996/oborel/obo-relations)
[![Build Status](https://travis-ci.org/oborel/obo-relations.svg?branch=master)](https://travis-ci.org/oborel/obo-relations)

This is the project page for RO, the OBO Relations Ontology

# Summary

RO is a collection of relations intended primarily for standardization across ontologies in the [OBO Foundry](http://obofoundry.org) and wider OBO library. It incorporates [ROCore](https://github.com/oborel/obo-relations/wiki/ROCore) upper-level relations such as [part of](http://purl.obolibrary.org/obo/BFO_0000050) as well as biology-specific relationship types such as [develops from](http://purl.obolibrary.org/obo/RO_0002202).

## Documentation

 * [RO Guide](https://oborel.github.io/obo-relations/)
 * [Main RO site](https://oborel.github.io/)

## Download

This is the main PURL for the ontology:

 * http://purl.obolibrary.org/obo/ro.owl

For all download products, see the [RO OBO page](http://obofoundry.org/ontology/ro.html)

## Browse

Currently the optimal way to browse RO is to use Protege and inspect ro.owl

See the [list of relations on OntoBee](http://www.ontobee.org/browser/term.php?o=RO&iri=http://www.w3.org/2002/07/owl%23ObjectProperty&graph=http://purl.obolibrary.org/obo/merged/RO) -- note that sometimes OntoBee fails to display the full hierarchy

## How to cite

Please cite RO by its GitHub URL [https://github.com/oborel/obo-relations](https://github.com/oborel/obo-relations) or its Zenodo DOI, [DOI: 10.5281/zenodo.32899](https://zenodo.org/record/3955125#.X3vzkZOpFyo) .

## Mailing list

 * http://groups.google.com/group/obo-relations

## Requesting new relations

Use [the GitHub issue tracker](https://github.com/oborel/obo-relations/issues) and/or the obo-relations mailing list.

# How to contribute to RO and join the RO working group
Please see our page on [Contributing to RO](https://github.com/oborel/obo-relations/blob/master/CONTRIBUTING.md).
