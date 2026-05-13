# Project Description

## Domain

The ontology formalises the **e-commerce domain**, modelling the
entities and relations that arise in an online retail setting:
agents (customers, sellers, employees, manufacturers, brands),
products (physical and digital), orders and their lifecycle states,
payments, addresses, reviews, categories, and shopping carts.

## Type of Ontology

The ontology is expressed in **OWL 2.0** and is designed to fit
within the **ALCQI** fragment of description logic, that is, the
extension of the basic Attributive Language with Complements (ALC)
by:

- **Q** — qualified number restrictions (≥n R.C, ≤n R.C);
- **I** — inverse roles (R⁻).

In addition to the ALCQI constructs, the role box (R-Box) employs
three standard role characteristics: *functional*,
*inverse-functional*, and *transitive*. No role hierarchies, role
compositions, nominals, or datatype reasoning beyond simple value
typing are introduced. The ontology is therefore decidable and falls
within the complexity class admitted by standard tableau-based
reasoners such as HermiT, which has been used to verify consistency
and to compute the classification of the asserted hierarchy.

## Architectural Overview

The ontology follows the three-layer organisation adopted in the
reference course materials (Cristani, U2.5 — *T-Box and A-Box*):

1. **T-Box (terminological component).** Defines the conceptual
   vocabulary of the domain. It is articulated into:
   - a hierarchy of *primitive concepts* (subsumption axioms only),
     headed by eight pairwise disjoint top-level classes —
     `Agent`, `Product`, `Order`, `Payment`, `Address`, `Review`,
     `Category`, `ShoppingCart` — and refined down to leaf concepts
     (e.g. `Smartphone`, `Ebook`, `DeliveredOrder`);
   - a set of *inclusion axioms* attaching necessary conditions to
     primitive concepts (for instance, every product must belong to
     at least one category and be produced by a manufacturer);
   - a set of *defined concepts*, introduced through equivalence
     axioms (≡), that exercise the full ALCQI expressivity. These
     include classes such as `PremiumCustomer`, `PopularProduct`,
     `BulkOrder`, `DigitalOnlyOrder`, `VerifiedReview`, and
     `TopReviewer`.

2. **R-Box (role component).** Defines 27 object properties grouped
   into 12 inverse pairs, together with 8 data properties. Role
   characteristics are declared where semantically appropriate:
   ten functional roles, two inverse-functional roles, and one
   transitive role (`hasSubCategory`, expressing the transitive
   containment between categories and sub-categories).

3. **A-Box (assertional component).** Contains 63 individuals
   instantiating the concepts and relations defined in the T-Box and
   R-Box. The A-Box is constructed so that the defined concepts are
   non-empty under reasoning, allowing the classifier to exhibit
   the intended inferences (for example, an individual customer
   asserted only as `Customer` is automatically reclassified as
   `PremiumCustomer` when it has been linked to five distinct
   delivered orders).

## Modelling Highlights

Several modelling choices warrant explicit mention:

- **Disjointness axioms** are used systematically (13 in total) to
  enforce mutual exclusivity between sibling concepts — most
  notably between order states, between physical and digital
  products, and between positive and negative reviews.

- **Qualified number restrictions** are central to most defined
  concepts. They express thresholds that are natural in the domain
  (a *bulk order* contains at least five products; a *highly rated
  product* has at least five positive reviews and no negative
  reviews) without resorting to extralogical rules.

- **Inverse roles** are exploited to avoid redundant assertion of
  symmetric relational facts. The inverse pair
  `writtenBy ≡ hasWritten⁻`, for instance, is leveraged in the
  definition of `Reviewer` and `TopReviewer`: only the direction
  `writtenBy` is asserted in the A-Box, and the reasoner derives
  the reverse direction during classification.

- **Universal and existential restrictions** are combined in
  defined classes such as `DigitalOnlyOrder` and `PurePhysicalOrder`,
  where the simultaneous use of `∃contains.C` and `∀contains.C`
  is required to capture the intended semantics ("contains at least
  one element of type C and nothing but elements of type C").

## Reasoning and Verification

The ontology has been validated using HermiT 1.4.3 within
Protégé 5.6.9. The reasoner confirms global consistency, derives the
inferred class hierarchy, and populates the defined concepts in
accordance with the assertions in the A-Box. Reported metrics:

- 58 classes (≈17 defined);
- 27 object properties (12 inverse pairs, 10 functional,
  2 inverse-functional, 1 transitive);
- 8 data properties;
- 63 individuals;
- 13 disjoint-class axioms;
- 0 inconsistencies.
