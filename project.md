# Project notes — E-Commerce Product Ontology

These are my design notes for the KR exam ontology. The README has the
"how to open it" part; this file is for the "why is it built like this"
part. I tried to keep close to the conventions Prof. Cristani used in
the slides — T-Box / R-Box / A-Box separation, ALCQI as the target
fragment, defined classes that actually exercise the constructs we
studied.

## Why e-commerce

I went through the six domains and e-commerce was the one where I could
genuinely justify every ALCQI construct without forcing it. A few
examples:

- **Number restrictions Q** are natural here. "A premium customer is
  someone who placed at least 5 delivered orders" is the canonical
  example — there is nothing artificial about it. Same for "popular
  product = at least 3 positive reviews", "bulk order = at least 5
  products", etc.
- **Inverse roles I** show up because relationships in e-commerce are
  bidirectional by nature: a customer *places* an order, an order is
  *placed by* a customer; a review is *written by* a customer, a
  customer *has written* a review. I only assert one direction and let
  the reasoner do the other.
- **Disjointness** is everywhere: an order is either pending, shipped,
  delivered or cancelled (never two of those); a product is either
  physical or digital; a review is either positive or negative.
- **Transitivity** has one obvious use, the sub-category relation
  between categories (smartphones ⊑ electronics, so anything in
  smartphones is in electronics too).

Other domains worked, but I would have had to invent constraints just
to use Q. Here the constraints exist on their own.

## DL fragment

The ontology lives in **ALCQI**:

- **ALC** — boolean connectives ¬, ⊓, ⊔ and the role restrictions
  ∃R.C, ∀R.C. This covers the entire skeleton.
- **Q** — qualified number restrictions ≥n R.C and ≤n R.C. Used in all
  the "at least / at most n related things of type C" defined classes
  (premium customer, popular product, bulk order, etc.).
- **I** — inverse roles R⁻. Twelve inverse pairs declared in the R-Box.
  The interesting case is `hasWritten ≡ writtenBy⁻`, which lets me
  define `Reviewer ≡ Customer ⊓ ≥1 hasWritten.Review` without having
  to assert `hasWritten` anywhere in the A-Box.

On top of ALCQI, the R-Box uses three standard role characteristics
from U2.5: **Functional**, **Inverse-functional**, **Transitive**
(transitive only on `hasSubCategory`).

I did *not* use role hierarchies, role composition, or nominals on
purpose — ALCQI is already what the exam asks for, and adding more
constructs would not make the model better, only harder to read.

## Architecture — T-Box, R-Box, A-Box

I follow the three-layer split from the slides (U2.5).

### T-Box, layer 1 — primitive concepts

The class hierarchy. Eight top concepts pairwise disjoint:

```
Agent | Product | Order | Payment | Address | Review | Category | ShoppingCart
```

Each is then specialised down to leaves. The interesting hierarchies:

- **Agent** → `Person` (split into `Customer`, `Seller`, `Employee`)
  and `Organization` (split into `Manufacturer`, `Brand`).
- **Product** → `PhysicalProduct` (`Electronics` → `Smartphone`,
  `Laptop`, `Tablet`; `Clothing` → `Shirt`, `Trousers`, `Shoes`;
  `Book`) and `DigitalProduct` (`Ebook`, `Software`, `MusicAlbum`).
- **Order** → `PendingOrder`, `ShippedOrder`, `DeliveredOrder`,
  `CancelledOrder` (disjoint, exhaustive in practice).
- **Review** → `PositiveReview`, `NegativeReview` (disjoint).

Disjointness axioms are declared at every level — 13 of them.

### T-Box, layer 2 — inclusion axioms on primitives

Necessary conditions attached to primitive concepts. These are the
"every X must..." constraints:

- every `Product` is `∃belongsToCategory.Category` and
  `∃producedBy.Manufacturer`;
- every `Order` is `∃contains.Product`, `∃placedBy.Customer`,
  `∃paidBy.Payment` and `∃hasShippingAddress.ShippingAddress`;
- every `Review` is `∃writtenBy.Customer` and
  `∃reviewsProduct.Product`;
- every `Customer` is `∃hasEmail.string`.

These force the reasoner to flag any individual missing a required
relation. They are necessary, not sufficient — primitive classes never
get a `≡`.

### T-Box, layer 3 — defined classes (≡)

This is where ALCQI actually shows up. About 17 defined classes. The
ones I care most about:

```
PremiumCustomer       ≡ Customer ⊓ ≥5 placed.DeliveredOrder
NewCustomer           ≡ Customer ⊓ ≤1 placed.Order
OrderlessCustomer     ≡ Customer ⊓ ≤0 placed.Order

PopularProduct        ≡ Product  ⊓ ≥3 hasReview.PositiveReview
UnreviewedProduct     ≡ Product  ⊓ ≤0 hasReview.Review
ControversialProduct  ≡ Product  ⊓ ≥1 hasReview.PositiveReview
                                 ⊓ ≥1 hasReview.NegativeReview
HighlyRatedProduct    ≡ Product  ⊓ ≥5 hasReview.PositiveReview
                                 ⊓ ≤0 hasReview.NegativeReview

BulkOrder             ≡ Order    ⊓ ≥5 contains.Product
ActiveOrder           ≡ Order    ⊓ (PendingOrder ⊔ ShippedOrder)
DigitalOnlyOrder      ≡ Order    ⊓ ∃contains.DigitalProduct
                                 ⊓ ∀contains.DigitalProduct
PurePhysicalOrder     ≡ Order    ⊓ ∃contains.PhysicalProduct
                                 ⊓ ∀contains.PhysicalProduct
MixedOrder            ≡ Order    ⊓ ∃contains.PhysicalProduct
                                 ⊓ ∃contains.DigitalProduct

VerifiedReview        ≡ Review   ⊓ ∃writtenBy.PremiumCustomer
ElectronicsBuyer      ≡ Customer ⊓ ∃placed.(Order ⊓ ∃contains.Electronics)
Reviewer              ≡ Customer ⊓ ≥1 hasWritten.Review
TopReviewer           ≡ Customer ⊓ ≥3 hasWritten.Review
LoyalSeller           ≡ Seller   ⊓ ≥10 sellsProduct.Product
```

A few things worth pointing out:

- `Reviewer` / `TopReviewer` use the inverse role `hasWritten`. I
  never assert it directly — the reasoner derives it from the
  `writtenBy` triples I do assert. This is the cleanest demonstration
  of the **I** part of ALCQI in the file.
- `DigitalOnlyOrder` uses both `∃` and `∀` on the same role. This is
  the standard ALC trick to say "contains at least one digital product
  *and* nothing but digital products". Just `∀contains.DigitalProduct`
  is not enough on its own — an order with zero items would trivially
  satisfy it.
- `ActiveOrder` is the only place where I use a `⊔` (union) on the
  right-hand side: an active order is one whose status is pending or
  shipped.
- `VerifiedReview` is interesting because it indirectly depends on
  another defined class (`PremiumCustomer`). The reasoner has to
  classify customers first, then propagate the inferences to reviews.

### R-Box

27 object properties, organised in 12 inverse pairs plus a few
standalone ones. Role characteristics:

- **Functional** (10): `placedBy`, `producedBy`, `hasBrand`,
  `hasShippingAddress`, `hasBillingAddress`, `paidBy`,
  `reviewsProduct`, `writtenBy`, `ownsCart`, `employedBy`.
  These are the "exactly one" relations.
- **Inverse-functional** (2): `paidBy` and `ownsCart`. A payment pays
  for exactly one order; a cart is owned by exactly one customer.
- **Transitive** (1): `hasSubCategory`. If smartphones ⊑ electronics
  and iphones ⊑ smartphones, then iphones ⊑ electronics.

8 data properties: `hasPrice`, `hasName`, `hasEmail`, `hasRating`,
`stockQuantity`, `orderDate`, `isbn`, `modelNumber`. All functional
except `hasEmail`.

### A-Box

63 individuals. The point of the A-Box is to make the defined classes
non-empty — otherwise the reasoner has nothing to classify and the
whole exercise is hollow. So I built the individuals around specific
inferences I wanted to fire:

| Individual    | Asserted as       | What the reasoner should infer                                            |
|---------------|-------------------|---------------------------------------------------------------------------|
| `john_doe`    | `Customer`        | `PremiumCustomer` (5 delivered orders), `TopReviewer` (4 reviews written), `ElectronicsBuyer` (one order with an `Electronics`) |
| `maria_rossi` | `Customer`        | `NewCustomer` (exactly 1 order)                                           |
| `alice_smith` | `Customer`        | `OrderlessCustomer` (0 orders), `Reviewer` (1 review written)             |
| `iphone15`    | `Smartphone`      | `PopularProduct` (3 positive reviews), `ControversialProduct` (3 pos + 1 neg) |
| `order005`    | `DeliveredOrder`  | `DigitalOnlyOrder` (contains only ebook + music album)                    |
| `order007`    | `PendingOrder`    | `BulkOrder` (5 products), `MixedOrder` (physical + digital), `ActiveOrder` |

The inverse roles fill in automatically when you start HermiT: asserting
`placedBy(order001, john_doe)` makes `placed(john_doe, order001)` appear
in the *Property assertions* panel for `john_doe`, even though I never
typed it.

## Numbers (after reasoning)

Protégé *Ontology metrics* reports:

- 58 classes (~17 of them defined),
- 27 object properties (12 inverse pairs, 10 functional,
  2 inverse-functional, 1 transitive),
- 8 data properties,
- 63 individuals,
- 13 disjoint-class axioms,
- 0 inconsistencies.

## What's done and what's not

Done:

- T-Box, R-Box and A-Box all in place;
- ALCQI fragment used in a non-trivial way (number restrictions and
  inverse roles both appear in defined classes that actually fire);
- reasoning verified with HermiT — no inconsistencies, classification
  produces the expected inferences listed above.

Not done / out of scope on purpose:

- no SWRL rules — ALCQI is enough for what the exam asks;
- no SHACL shapes — same reason;
- no SPARQL example queries (could be a small extra appendix if
  needed, but the reasoner output is already the main artifact).

## Sources

- Course slides (U2.5 T-Box and A-Box, U2.6 ALC semantics,
  U3.3 Extensions of ALC, U3.1 Tableau).
- Protégé 5.6.9 user guide for HermiT setup.
