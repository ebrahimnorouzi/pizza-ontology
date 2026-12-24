# Requirements (eXtreme Design scoping)

eXtreme Design (XD) builds an ontology in small iterations. Each iteration takes one user story,
turns it into competency questions (CQs), finds the ontology design pattern (ODP) that answers
them, specialises that pattern, and tests the result against the CQs before the next iteration
starts. Each iteration here ends in a release with its own semantic version.

## User stories

| Story | As a... | I want to... | so that... | Iteration |
|---|---|---|---|---|
| S1 | pizzeria owner | describe what each pizza on my menu is made of - its base and toppings | customers can see the ingredients | 1 (v0.2.0) |
| S2 | customer | know which pizzas suit a vegetarian diet and how hot each one is | I can choose quickly | 2 (v0.3.0) |
| S3 | pizzeria owner | give every pizza on the menu a price in a currency | the menu can be printed and compared | 3 (v0.4.0) |

## Competency questions

| CQ | Question | Story | Answered by | Test |
|---|---|---|---|---|
| CQ1 | What are the base and the toppings of a given pizza? | S1 | `docs/cq/cq1-components.rq` | `src/sparql/cq1_every_pizza_has_a_base.rq` |
| CQ2 | Which pizzas have a given topping, e.g. mozzarella? | S1 | `docs/cq/cq2-pizzas-with-topping.rq` | `src/sparql/cq2_toppings_are_toppings.rq` |
| CQ3 | Which pizzas are spicy? | S1 | `docs/cq/cq3-spicy-pizzas.rq` (needs the reasoner) | `src/sparql/every_kind_of_diavola_has_some_topping_that_is_a_spicy_toppi.rq` |
| CQ4 | Which pizzas are vegetarian? | S2 | `docs/cq/cq4-vegetarian-pizzas.rq` | `src/sparql/cq4_vegetarian_pizzas_have_no_meat.rq` |
| CQ5 | How hot is a given pizza? | S2 | `docs/cq/cq5-spiciness.rq` | `src/sparql/cq5_every_pizza_has_a_spiciness_level.rq` |
| CQ6 | How much does a given pizza cost, and in which currency? | S3 | `docs/cq/cq6-prices.rq` | `src/sparql/cq6_every_pizza_has_a_price.rq` |
| CQ7 | Which pizzas cost less than 10 euros? | S3 | `docs/cq/cq7-cheaper-than-10.rq`; the class `pizza under 10 euros`, `docs/cq/cq7-pizza-under-10-euros.rq` (needs the reasoner) | `src/sparql/every_menu_price_in_the_data_has_a_value.rq` |

Since 1.1.0 every question has a test. CQ3's asks the axiom that makes `Diavola` spicy - a spicy
salami topping - since the build asks the asserted axioms, where `SpicyPizza` has no subclass yet.
CQ7 has a second test, `src/sparql/every_menu_price_in_the_data_has_a_currency.rq`: each price
says its currency. The three were proposed by OntoBoard's assistant (*Competency questions*).

## Contextual statements

- A pizza has exactly one kind of base and one or more toppings.
- Toppings are grouped as cheese, meat, vegetable and fruit toppings; some are spicy.
- A menu item is a particular pizza with its own base, toppings, diet category, spiciness level
  and price.
- A price's value is an `xsd:float`, the range the Price pattern gives `hasValue`. Up to 1.0.0
  the values were written as `xsd:decimal`, which no float range admits: HermiT found the
  ontology inconsistent, ELK did not see it.

## Reasoning requirements

- **SpicyPizza** is *defined*, not asserted: any pizza with at least one spicy topping. The
  reasoner must place `Diavola` under it, because spicy salami is a spicy topping.
- **CheesyPizza** likewise: any pizza with at least one cheese topping.
- **pizza under 10 euros** (`PIZZA_0001000`, 1.1.0) is defined too: any pizza with a menu price in
  euros whose value is below 10 (`xsd:float[< 10.0]`). The reasoner must put the margherita and
  funghi menu items under it.
- The classes and their toppings stay within what ELK classifies. The prices' datatype and the
  facet of *pizza under 10 euros* are outside OWL 2 EL: only an OWL 2 DL reasoner reads them, so
  since 1.1.0 the project's reasoner is HermiT (`reasoner: HermiT` in
  `src/ontology/pizza-odk.yaml`): ODK's build, its releases and the continuous integration all
  reason with it. The ontology is in OWL 2 DL, which `validate_profile` checks.

## Patterns chosen

Each chosen in *OntoBoard → ROBOT → Pattern library...* by searching for the CQ's words. The
library answers with patterns whose own competency questions match. All three are sound: the
library's reasoner check (`patterns/soundness.tsv` in OntoBoard) found each consistent with no
unsatisfiable class.

| Iteration | Pattern (library id) | Its own CQs | Specialised as |
|---|---|---|---|
| 1 | Componency (`componency`) | What are the components of this entity? What is this entity a component of? | `Pizza`, `PizzaBase`, `PizzaTopping` ⊑ `Object`; `hasBase`, `hasTopping` ⊑ `hasComponent` |
| 2 | Classification (`classification`) | What concept classifies this entity? What entities are classified by this concept? | `DietCategory`, `SpicinessLevel` ⊑ `Concept`; menu items `isClassifiedBy` `vegetarian`, `mild`, `hot` |
| 3 | Price (`price`) | How much does a given item cost, and in which currency? | `MenuPrice` ⊑ `Price`; `euro` a `Currency`; `hasPrice`, `hasCurrency`, `hasValue` |

Source: the ontology design patterns are from the ODP portal
(ontologydesignpatterns.org), bundled with OntoBoard; each import keeps the pattern's own IRIs.
