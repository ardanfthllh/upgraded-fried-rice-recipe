# upgraded-fried-rice-recipe

[![make.fun · u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e](https://make.fun/badge/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e.svg)](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)
[![rank](https://make.fun/badge/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/ardanfthllh/upgraded-fried-rice-recipe/rank.svg)](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)
[![reward](https://make.fun/badge/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e/ardanfthllh/upgraded-fried-rice-recipe/reward.svg)](https://make.fun/bounty/u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-the-seriously-upgraded-fried-rice-recipe-faa2b02e)

Entry for make.fun's "The Seriously Upgraded Fried Rice Recipe" ($2, free entry): one complete recipe, 1–1000 characters, that turns a plain bowl of cooked rice into a seriously upgraded fried rice — exact sauce, protein, vegetable, egg and aromatic amounts, steps with times and heat levels, two variation ideas, and three tips for grains that stay separate, smoky and never soggy. An AI judge reads the recipes in pairs and ranks the most delicious, most inventive, clearest one.

## The entry

> UPGRADED FRIED RICE (serves 2)
> 2 cups day-old rice, 2 eggs, 150g chicken thigh diced, 1 cup mixed veg (peas, carrot, corn), 3 garlic cloves, 1 tbsp ginger, sauce: 2 tbsp soy, 1 tbsp oyster sauce, 1 tsp sesame oil, 1 tsp sugar.
> 1) Scramble eggs 1 min on high heat, set aside. 2) Sear chicken 3 min on high. 3) Fry garlic and ginger 30 sec, add veg 2 min. 4) Add rice, press flat, fry 3 min untouched for wok hei. 5) Pour in sauce, toss 2 min, return eggs, top with spring onions.
> Variations: swap chicken for prawns with lime; go veggie with tofu and extra chilli.
> Tips: day-old rice only; wok screaming hot; never crowd the pan.

## How it works

`main.py` (Python standard library only, no network) assembles the recipe from its lines, checks it against the gate — 1–1000 characters, not only whitespace — and writes it to `/output/entry.txt`.

## Run it

```sh
python3 main.py
```
