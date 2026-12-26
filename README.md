# E-commerce ontology

OWL 2 ontology of an online shop: customers, products, orders, payments, addresses, reviews, categories and carts. It is written in the description logic ALCQI, with Protégé 5.6.9, and checked with the reasoner HermiT 1.4.3.

Knowledge representation project, University of Verona, 2026.

## Content

| | |
|---|---|
| Classes | 57, of which 17 defined by an equivalence |
| Object properties | 27 |
| Data properties | 8 |
| Individuals | 63 |

The counts come from `ecommerce_ontology.owl`. `project.md` and the report say 58 classes: the file has 57.

The defined classes are the ones the reasoner works on. For example, a customer with at least five delivered orders becomes a `PremiumCustomer`, and a review written by a premium customer becomes a `VerifiedReview`.

## Open it

1. Install [Protégé](https://protege.stanford.edu/).
2. Open `ecommerce_ontology.owl`.
3. Choose HermiT in the Reasoner menu and start it.
4. Select "Inferred" in the class view to see where the individuals end up.

## Files

| File | Content |
|---|---|
| `ecommerce_ontology.owl` | The ontology |
| `project.md` | Design notes |
| `report.pdf`, `report.tex` | Report |

## Licence

MIT, see [LICENSE](LICENSE).

## Author

Jacopo Parretti
