This page collects research notes, product assumptions, and modelling decisions for Watered.

The goal is not to turn Watered into a medical app. The goal is to make clear, honest product decisions based on reasonable evidence, and to document where assumptions are still early or uncertain.

## Research Principles

Watered should:

- use clear language
- avoid false precision
- separate research from implementation
- document assumptions before they become code
- distinguish product modelling from medical advice
- keep room for future refinement

Watered should not:

- present estimates as clinical facts
- give medical guidance
- hide important assumptions inside code
- treat all drinks as identical when the evidence suggests otherwise

---

# Hydration Contribution And Alcohol Impact

Related milestone: `0.1 Core Model`  
Related ticket: `#1 Define hydration contribution and alcohol impact assumptions`  
Status: Initial decision recorded

## Product Question

How should Watered model drinks that affect hydration differently?

A simple “water percentage” model is too limited. Some drinks are not plain water but still count toward fluid intake. Other drinks, especially alcoholic drinks, may contain fluid while also increasing hydration need.

We need language and modelling concepts that are useful without pretending to be medically exact.

## Terminology Decision

Use:
```text
hydrationContributionRatio
```
Do NOT use:
```text
waterPercentage
```

Reason: `waterPercentage` sounds like chemical water content. That is not what Watered is modelling.

`hydrationContributionRatio` means:
How much of this drink's volume should count toward hydration progress?

Examples:
- 1.0 = 100% of the drink volume counts
- 0.5 = 50% of the drink volume counts
- 0.0 = none of the drink volume counts

---

## Current 0.1 Assumption
For the current basic drink types, Watered will start with:
```
water: 1.0
tea: 1.0
coffee: 1.0
juice: 1.0
other: 1.0
```
These are early product assumptions, not medical advice.