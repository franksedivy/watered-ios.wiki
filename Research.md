# Research: Hydration Contribution Model

Last updated: `2026-08-19`

## Purpose

This page records the research and product reasoning behind how Watered estimates hydration contribution from different drink types.

This is not medical advice. It is product research used to guide early app modelling decisions.

## Current Model Decision

Watered separates physical liquid consumed from estimated hydration contribution.

Example:

- `totalVolume`: how much liquid the user drank
- `totalWaterVolume`: estimated water contribution from those drinks
- `hydrationProgress`: progress toward the daily hydration target
- `remainingHydrationVolume`: estimated hydration still needed

This means `1 L` of juice still counts as `1 L` consumed, but may contribute less than `1 L` toward the hydration target.

## Why Not Count Everything As 1.0?

General hydration guidance says that many beverages contribute to daily fluid intake, including tea, coffee, milk, juice, and other drinks.

However, Watered currently wants to show a more nuanced hydration target. A drink can be mostly water while still containing sugars, solids, caffeine, alcohol, or other compounds. For `0.1`, we use approximate water-content ratios rather than treating every drink as identical to water.

## Current App Ratios

- Water: `1.0`
- Coffee: `0.99`
- Tea: `0.99`
- Juice: `0.89`
- Other: unknown

`Other` is unknown on purpose. The app should not silently guess hydration contribution for a custom drink.

## Research Notes

Mayo Clinic notes that fluid needs vary by person, activity, environment, and health. It also states that water is not the only source of hydration and that other liquids can count toward daily fluid intake.

The Beverage Hydration Index research suggests that hydration effect is not only about water percentage. Some beverages may be retained differently because of nutrients or electrolytes. This means our current ratios are a simple early model, not a full physiological hydration model.

USDA FoodData Central is a useful source for beverage water-content data. It supports the idea that drinks like tea, coffee, and juice are mostly water, but not all exactly equivalent.

## Product Interpretation

For `0.1`, Watered uses simple estimated water contribution.

This gives us a model that is:

- easy to explain
- easy to test
- good enough for early UI behaviour
- flexible enough to improve later

The app should avoid presenting these values as medical precision.

## Future Research

Later milestones may need deeper modelling for:

- alcohol
- sports drinks and electrolytes
- milk
- smoothies
- soups
- user-defined drinks
- caffeine sensitivity
- HealthKit-informed recommendations
- activity, weather, and body-size adjustments

Alcohol should probably become a separate model rather than just another water-content ratio, because it may affect hydration needs differently from ordinary beverages.

## Sources

- Mayo Clinic: Water: How much should you drink every day?  
  https://www.mayoclinic.org/healthy-lifestyle/nutrition-and-healthy-eating/in-depth/water/art-20044256

- Maughan et al., American Journal of Clinical Nutrition: Beverage Hydration Index  
  https://ajcn.nutrition.org/article/S0002-9165%2822%2906556-X/fulltext

- USDA FoodData Central  
  https://fdc.nal.usda.gov/