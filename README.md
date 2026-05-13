# E-Commerce Product Ontology

KR exam project — University of Verona, Computer Science, A.Y. 2025–26.
Author: Jacopo Parretti.

Out of the six domains Prof. Cristani proposed (Academic, Healthcare, Smart
Home, E-Commerce, Cultural Heritage, Transportation), I picked
**E-Commerce**.

The deliverable is `ecommerce_ontology.owl` — an OWL 2.0 ontology in the
**ALCQI** description-logic fragment, built in Protégé 5.6.9 and checked
with HermiT 1.4.3.

## Files

```
.
├── ecommerce_ontology.owl       deliverable, the actual OWL file
├── project.md                   how the ontology works (design notes)
└── README.md
```

## Run it

Open in Protégé:

1. `File ▸ Open…` → `ecommerce_ontology.owl`
2. `Reasoner ▸ HermiT 1.4.3.456` → `Start reasoner`
3. *Entities* tab → switch class hierarchy from *Asserted* to *Inferred*
4. *Individuals* tab → pick `john_doe` or `iphone15` and check the
   yellow inferred types

## Details

See [`project.md`](project.md) for the full write-up: design choices,
the ALCQI fragment used, the T-Box / R-Box / A-Box breakdown, and the
inferences you can verify with the reasoner.
