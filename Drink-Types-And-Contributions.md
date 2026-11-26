The bundled catalogue contains **60 drinks across ten categories**. Values below describe the generic recipes used by the app, not measured universal composition, brand averages or medical guidance.

## Reading the tables

Goal credit and water content are separate percentages of consumed volume. Caffeine is shown per shot or per 100 ml, not per serving. Zero means known absence; Unknown means no supported estimate. Serving defaults are suggestions in millilitres. Water uses the form's unit-based fallback; a chosen amount or restored draft takes precedence over every default.

Coffee with shots supports 0–4; regular preparation is the default. Non-alcoholic options retain unknown exact ABV, bounded at 0.5%, and receive 95% goal credit. All entries are active. History preserves captured facts; catalogue changes apply only to new logs and repeats.

The manifest explicitly names category files. Missing or invalid required content fails the whole load rather than returning a partial catalogue. Content is `development-25`, schema `6`, manifest `1`, calculation `5`. [Detailed recipe scopes and sources](https://github.com/franksedivy/watered-ios/blob/main/Docs/Drink-Catalogue-Files.md) explain the estimates; [[Hydration Model]] explains calculations.

## Water

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Still water | Form default | 100% | 100% | 0 | Alcohol 0 |
| Sparkling water | Form default | 100% | 100% | 0 | Alcohol 0 |
| Infused water | Form default | 100% | 100% | 0 | Alcohol 0 |
| Coconut water | Form default | 95% | 95% | 0 | Alcohol 0 |

## Coffee

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Latte | 250 | 90.6% | 90% | regular: 60 mg/shot; decaf: 5 mg/shot | 2 shots by default; Alcohol 0 |
| Cappuccino | 250 | 91% | 90% | regular: 60 mg/shot; decaf: 5 mg/shot | 1 shot by default; Alcohol 0 |
| Iced coffee | 250 | 99% | 98% | regular: 60 mg/shot; decaf: 5 mg/shot | 2 shots by default; Alcohol 0 |
| Espresso | 30 | 95% | 92% | regular: 60 mg/shot; decaf: 5 mg/shot | 1 shot by default; Alcohol 0 |
| White coffee | 250 | 98.1% | 98% | regular: 40 mg/100 ml; decaf: 2 mg/100 ml | Alcohol 0 |
| Cold brew | 250 | 99% | 98% | regular: 50 mg/100 ml; decaf: 5 mg/100 ml | Alcohol 0 |
| Americano | 250 | 99.4% | 98% | regular: 60 mg/shot; decaf: 5 mg/shot | 2 shots by default; Alcohol 0 |

## Tea

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Black tea | 250 | 99% | 100% | regular: 20 mg/100 ml; decaf: 2 mg/100 ml | Alcohol 0 |
| Green tea | 250 | 99% | 100% | regular: 12 mg/100 ml; decaf: 2 mg/100 ml | Alcohol 0 |
| White tea | 250 | 99% | 100% | regular: 12 mg/100 ml; decaf: 2 mg/100 ml | Alcohol 0 |
| Herbal tea | 250 | 99% | 100% | 0 | Alcohol 0 |
| Matcha | 250 | 99% | 99% | regular: 24 mg/100 ml | Alcohol 0 |
| Matcha latte | 250 | 92% | 92% | regular: 24 mg/100 ml | Alcohol 0 |
| Bubble milk tea | 250 | 93% | 93% | regular: 24 mg/100 ml | Alcohol 0 |
| Bubble fruit tea | 250 | 95% | 95% | regular: 12 mg/100 ml; caffeine-free: 0 mg/100 ml | Alcohol 0 |
| Yerba mate | 250 | 99% | 99% | regular: 32 mg/100 ml | Alcohol 0 |
| Iced tea | 330 | 95% | 95% | regular: 8 mg/100 ml; caffeine-free: 0 mg/100 ml | Alcohol 0 |

## Juices

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Fruit juice | 250 | 90% | 90% | 0 | Alcohol 0 |
| Vegetable juice | 250 | 95% | 95% | 0 | Alcohol 0 |
| Smoothie | 250 | 85% | 85% | 0 | Alcohol 0 |
| Aloe vera drink | 250 | 90% | 95% | 0 | Alcohol 0 |

## Soft Drinks

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Cola | 330 | 90% | 93% | regular: 10 mg/100 ml; caffeine-free: 0 mg/100 ml | Alcohol 0 |
| Lemonade | 330 | 90% | 96% | 0 | Alcohol 0 |
| Tonic water | 200 | 90% | 95% | 0 | Alcohol 0 |
| Fruit soda | 330 | 90% | 95% | 0 | Alcohol 0 |
| Ginger beer | 330 | 90% | 93% | 0 | Alcohol 0 |
| Squash | 250 | 95% | 98% | 0 | Alcohol 0 |

## Wellness

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Kombucha | 250 | 95% | 98% | regular: 4 mg/100 ml | Alcohol unknown |
| Vitamin drink | 500 | 95% | 97% | 0 | Alcohol 0 |
| CBD drink | 250 | 95% | 98% | 0 | Alcohol 0 |

## Sports & Energy

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Energy drink | 250 | 90% | 93% | regular: 32 mg/100 ml | Alcohol 0 |
| Sports drink | 500 | 95% | 96% | 0 | Alcohol 0 |
| Electrolyte drink | 500 | 95% | 99% | 0 | Alcohol 0 |
| Protein shake | 300 | 90% | 90% | 0 | Alcohol 0 |

## Milk & Alternatives

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Milk | 250 | 90% | 90% | 0 | Alcohol 0 |
| Oat milk | 250 | 90% | 92% | 0 | Alcohol 0 |
| Soy milk | 250 | 90% | 94% | 0 | Alcohol 0 |
| Almond milk | 250 | 95% | 97% | 0 | Alcohol 0 |
| Coconut milk | 250 | 95% | 97% | 0 | Alcohol 0 |
| Rice milk | 250 | 90% | 90% | 0 | Alcohol 0 |
| Kefir | 250 | 90% | 90% | 0 | Alcohol 0 |
| Drinking yoghurt | 250 | 85% | 85% | 0 | Alcohol 0 |
| Milkshake | 300 | 85% | 85% | 0 | Alcohol 0 |
| Chocolate milk | 250 | 85% | 87% | regular: 2 mg/100 ml | Alcohol 0 |
| Hot chocolate | 250 | 85% | 85% | regular: 2 mg/100 ml | Alcohol 0 |
| Ayran | 250 | 95% | 95% | 0 | Alcohol 0 |

## Alcohol

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Beer | 330 | 0% | 4% ABV → 94%; 4.5% ABV → 93.5%; 5% ABV → 93%; 5.5% ABV → 92.5%; 6% ABV → 92%; non-alcoholic 97% | 0 | ABV 4%, 4.5%, 5%, 5.5%, 6%; default 5%; Non-alcoholic available |
| Cider | 330 | 0% | 4% ABV → 92%; 4.5% ABV → 91.5%; 5% ABV → 91%; 5.5% ABV → 90.5%; 6% ABV → 90%; non-alcoholic 95% | 0 | ABV 4%, 4.5%, 5%, 5.5%, 6%; default 4.5%; Non-alcoholic available |
| Wine | 175 | 0% | 11% ABV → 89%; 12% ABV → 88%; 13% ABV → 87%; 14% ABV → 86%; 15% ABV → 85%; non-alcoholic 97% | 0 | ABV 11%, 12%, 13%, 14%, 15%; default 13%; Non-alcoholic available |
| Cocktail | 200 | 0% | 5% ABV → 90%; 10% ABV → 85%; 15% ABV → 80%; 20% ABV → 75%; 25% ABV → 70%; non-alcoholic 95% | Unknown | ABV 5%, 10%, 15%, 20%, 25%; default 10%; Non-alcoholic available |
| Sparkling wine | 125 | 0% | 10% ABV → 90%; 11% ABV → 89%; 12% ABV → 88%; 13% ABV → 87%; 14% ABV → 86%; non-alcoholic 97% | 0 | ABV 10%, 11%, 12%, 13%, 14%; default 12%; Non-alcoholic available |
| Fortified wine | 50 | 0% | 14% ABV → 82%; 16% ABV → 80%; 18% ABV → 78%; 20% ABV → 76%; 22% ABV → 74% | 0 | ABV 14%, 16%, 18%, 20%, 22%; default 18% |
| Spirits | 25 | 0% | 30% ABV → 72%; 40% ABV → 63%; 50% ABV → 54%; 60% ABV → 44% | 0 | ABV 30%, 40%, 50%, 60%; default 40% |
| Liqueur | 25 | 0% | 15% ABV → 70%; 20% ABV → 65%; 25% ABV → 60%; 30% ABV → 55%; 35% ABV → 50%; 40% ABV → 45% | Unknown | ABV 15%, 20%, 25%, 30%, 35%, 40%; default 20% |

## Other

| Drink | Default ml | Goal credit | Water | Caffeine | Preparation |
| --- | ---: | ---: | --- | --- | --- |
| Broth | 250 | 95% | 99% | 0 | Alcohol 0 |
| Miso soup | 250 | 95% | 97% | 0 | Alcohol 0 |

## Recipe boundaries

Amounts refer to consumed prepared liquid: exclude unconsumed ice and bubble-tea toppings. Coffee with milk and mixed drinks use fixed recipes; milk preferences, nutrition, CBD dosage and custom recipes are not modelled. Cold brew is ready-to-drink, protein shake is prepared with water, and coconut milk is a carton beverage rather than canned cooking milk.

Catalogue research remains in the research pages and source reference. Retired or missing definitions remain readable in history but cannot be newly selected. Remote catalogue delivery, automatic history recalculation and historical Health export are not implemented.
