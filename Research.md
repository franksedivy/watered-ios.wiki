# Research

This page collects research notes, product assumptions, and modelling decisions for Watered.

Watered is not a medical app. The aim is to make useful everyday hydration decisions while being honest about assumptions, uncertainty, and future research needs.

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

# Drink Hydration Modelling

Related milestone: `0.1 Core Model`  
Related tickets: `#1`, `#2`, `#3`, `#4`, `#5`  
Status: Initial decision recorded

## Product Question

How should Watered model drinks that affect hydration differently?

A simple “hydration percentage” model is too vague. It mixes several different ideas:

- how much water a drink physically contains
- how much that drink contributes to hydration
- how the body retains or excretes fluid after drinking it
- whether the drink creates extra hydration need
- whether the drink deserves a health or quality caution

These should not all be squeezed into one value.

## Key Terminology

Watered should separate these concepts:

### `waterContentRatio`

How much of the drink volume is physically water.

Examples:

```text
1.0 = 100% water by volume
0.89 = 89% water by volume
0.0 = no water content
```

This is the best concept for the current `0.1 Core Model`.

### `hydrationEffectRatio`

How much the drink behaves like water from a hydration/retention point of view.

This is more complex than water content because drinks can include electrolytes, sugars, protein, caffeine, alcohol, and other components that affect fluid retention.

This should not be implemented in `0.1`.

### `hydrationBurden`

How much extra hydration need a drink creates.

This is especially relevant for alcohol. An alcoholic drink contains water, but alcohol can also increase urine output and may worsen hydration depending on context.

This should not be implemented in `0.1`.

## Naming Decision

For the first implementation, use:

```text
waterContentRatio
```

Avoid:

```text
waterPercentage
hydrationContributionRatio
```

Reason:

`waterPercentage` sounds casual and less model-like.

`hydrationContributionRatio` is ambiguous. It could mean physical water content, or it could mean hydration effect in the body. Those are not the same thing.

`waterContentRatio` is clearer for the first model because it only answers:

```text
How much of this drink's volume is water?
```

## Current 0.1 Assumption

For the current basic drink types, Watered will start with approximate placeholder values:

```text
water: 1.0
tea: 1.0
coffee: 0.99
juice: 0.89
other: 1.0
```

Notes:

- These are early product assumptions, not medical advice.
- Tea and coffee values assume ordinary brewed drinks without added milk or sugar.
- Juice uses orange juice as a rough reference point from Beverage Hydration Index research.
- `other` defaults to `1.0` for now because it is unknown and generic.
- These values can become user-editable or product-specific later.

## Juice Decision

Juice should not automatically be treated as “bad for hydration” because it contains sugar.

The better distinction is:

```text
juice has water content
juice may also deserve a sugar caution
```

Beverage Hydration Index research listed orange juice as about 89% water by volume. In that study, orange juice did not behave meaningfully worse than water over the measured period.

Product decision:

```text
juice.waterContentRatio = 0.89
```

Future caution idea:

```text
juice.drinkCaution = highSugar
```

This keeps hydration modelling separate from drink quality messaging.

## Coffee And Tea Decision

Coffee and tea can count toward daily fluid intake.

NHS guidance includes tea and coffee as drinks that count toward daily fluid intake. Mayo Clinic also notes that tea and coffee can help meet daily fluid needs.

Product decision:

```text
tea.waterContentRatio = 1.0
coffee.waterContentRatio = 0.99
```

This may be refined later if Watered supports milk, sugar, espresso, or custom drink recipes.

## Alcohol Decision

Alcohol should not be modelled as a negative water content ratio.

Avoid:

```swift
beer.waterContentRatio = -0.2
```

Reason:

That makes no physical sense. Beer still contains water.

Also avoid using a simple negative hydration contribution:

```swift
beer.hydrationContributionRatio = -0.2
```

Reason:

That implies false precision. Alcohol’s effect depends on:

- ABV
- serving size
- amount consumed
- whether the person is already dehydrated
- food intake
- electrolytes
- time window
- individual body context

Instead, Watered should eventually model alcohol using a separate concept:

```text
hydrationBurden
```

Meaning:

```text
How much extra hydration need does this drink create?
```

## Future Alcohol Model

Possible future model:

```text
baseDailyGoal
waterContent
hydrationEffect
hydrationBurden
adjustedDailyGoal
remainingHydration
```

Example:

```text
Water:
- adds water content
- creates no hydration burden
