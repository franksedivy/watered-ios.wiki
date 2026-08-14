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

Juice:
- adds water content
- may have a sugar caution

Beer:
- adds water content
- may create hydration burden because of alcohol

Wine or spirits:
- add some water content
- may create larger hydration burden depending on alcohol content
```

This means alcoholic drinks should eventually increase the adjusted daily hydration target rather than being forced into the same ratio used for ordinary drinks.

## Current Implementation Direction

For `0.1 Core Model`:

```text
Implement waterContentRatio for current drink types.
Use waterContentRatio to calculate water volume from a drink entry.
Do not implement hydrationEffectRatio yet.
Do not implement alcohol-specific hydrationBurden yet.
Document alcohol as a future modelling concern.
```

## Ticket Impact

Issue `#1` should capture this decision.

Issue `#2` should probably be renamed from:

```text
Add Hydration Contribution Ratio To Drink Types
```

to:

```text
Add Water Content Ratio To Drink Types
```

Issue `#3` should probably be renamed from:

```text
Add Hydration Volume To DrinkEntry
```

to:

```text
Add Water Volume To DrinkEntry
```

Reason:

At this stage, the model is calculating the estimated water content of a logged drink, not the full biological hydration effect.

## Research Summary

Mayo Clinic says water is not the only way to increase fluid intake. Tea, coffee, milk, soda, sports drinks, and vegetable and fruit juices can contribute fluid, though some drinks should be limited because of sugar, salt, or calories.

NHS guidance says water, lower-fat milk, sugar-free drinks, tea, and coffee count toward daily fluid intake. NHS also advises limiting fruit juice and smoothies because of sugar.

Beverage Hydration Index research suggests that some beverages behave similarly to water over a short measurement period, while drinks such as oral rehydration solution and milk may produce greater short-term fluid retention.

Alcohol is different. It can increase urine output and may reduce fluid retention, but the size of the effect depends on drink strength, dose, hydration state, and context.

## Product Guardrails

Watered should:

- be useful for everyday hydration tracking
- make assumptions explicit
- avoid presenting estimates as medical advice
- separate water content from hydration effect
- separate hydration modelling from drink quality warnings
- treat alcohol as a future advanced model
- allow future refinement when better modelling is available

Watered should not:

- claim exact clinical hydration effects
- use negative water content ratios
- treat all alcoholic drinks as equal
- mix sugar, caffeine, and alcohol warnings into one vague percentage
- imply that water content and hydration effect are the same thing

## Follow-Up Ideas

Potential future tickets:

```text
Research alcohol hydration burden
Model hydration burden for alcoholic drinks
Add drink caution metadata
Research caffeine and hydration impact
Research sugar-heavy drinks and product messaging
Research electrolyte drinks and post-exercise hydration
Add adjusted daily hydration goal
Support custom drink types
Support user-editable water content ratios
```

## Sources

- Mayo Clinic: Water, how much should you drink every day?  
  https://www.mayoclinic.org/healthy-lifestyle/nutrition-and-healthy-eating/in-depth/water/art-20044256

- NHS: Water, drinks and hydration  
  https://www.nhs.uk/live-well/eat-well/food-guidelines-and-food-labels/water-drinks-nutrition/

- NHS: Dehydration  
  https://www.nhs.uk/conditions/dehydration/

- Mayo Clinic: Caffeine, is it dehydrating or not?  
  https://www.mayoclinic.org/healthy-lifestyle/nutrition-and-healthy-eating/expert-answers/caffeinated-drinks/faq-20057965

- Maughan et al.: Beverage Hydration Index  
  https://pubmed.ncbi.nlm.nih.gov/26702122/

- Shirreffs and Maughan: Restoration of fluid balance after exercise-induced dehydration  
  https://doi.org/10.1152/jappl.1997.83.4.1152

- Wijnen et al.: Post-exercise rehydration and beer alcohol content  
  https://pmc.ncbi.nlm.nih.gov/articles/PMC5066341/
