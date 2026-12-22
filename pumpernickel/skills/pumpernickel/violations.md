# Violations

"Blocks" means a draft can't be committed, or a change to the plan or the inventory is refused,
until it is fixed. "Warns" means it can go ahead: fix it if you can, and otherwise tell the
user.

A change to a saved plan is refused only for blocking violations it would add.

| Code | Effect | Meaning | Fix |
| --- | --- | --- | --- |
| `range_reversed` | blocks | The plan ends before it starts. | Correct `starts_on` and `days`. |
| `range_too_long` | blocks | The plan is longer than a month. | Plan fewer days. |
| `unknown_event` | blocks | An `event_id` isn't in this plan, is another kind of event, or is listed twice. | Take ids from the planning context; leave `event_id` out for a new event. |
| `in_the_past` | blocks | A new or moved event starts before now. | Give it a later time. |
| `meal_outside_range` | blocks | A meal is outside the plan's days. | Move it inside, or change `starts_on` and `days`. |
| `meal_needs_food` | blocks | A meal has neither a dish nor a name. | Give `dish_id`, `new_dish` or `name`. |
| `servings` | blocks | A meal with a dish has no servings, or a meal without one has them. | Add `servings` for a dish, remove them for a name only. |
| `unknown_dish` | blocks | There is no dish with this `dish_id`. | Use an id from the context or `search_recipes`, or write it under `new_dishes`. |
| `unknown_recipe` | blocks | There is no recipe with this `recipe_id`. | Use a prep recipe's id from the context, or write it under `new_prep_recipes`. |
| `prep_needs_prep_recipe` | blocks | A prep cook uses a dish's recipe, which makes nothing to keep. | Use a prep recipe, or plan a meal instead. |
| `done_changed` | blocks | An event that is done was changed or left out. | List it exactly as it was. |
| `strict_food_rule` | blocks | A recipe uses an ingredient an allergy, intolerance or firm diet rules out. | Use another dish, or a new one without the ingredient. Never weaken the rule to pass. |
| `extreme_restriction` | blocks | A day of three or more meals, all with dishes, has far too little energy. | Add food or pick bigger dishes. |
| `ingredient_not_reviewed` | warns | A new ingredient may have the wrong category, so the strict rules may miss it. | Check it against the rules yourself and tell the user if in doubt. |
| `food_rule_not_checked` | warns | Part of a strict rule can't be checked automatically. | Read every meal and prep cook for it yourself, with `get_dish` for library dishes, write a new prep recipe instead of a library one, and tell the user it isn't checked. |
| `missing_ingredients` | warns | A meal or prep cook lacks food when it starts. | Add a grocery trip or prep cook before it, move it or swap it. |
| `cooking_time_exceeded` | warns | A day needs more active cooking than the profile or its tags allow. | Pick quicker dishes, use leftovers or move cooking to another day. |
| `kcal_below_goal` | warns | Days of three or more meals, all with dishes, average less energy than the user's own range or, without one, suits the goals. | Pick more filling dishes or add to them. No day goes under `kcal_min`. With an eating disorder, illness or pregnancy, add food but don't bring up calories. |
| `kcal_above_goal` | warns | Days of three or more meals, all with dishes, average more energy than the user's own range or, without one, suits the goals. | Pick lighter dishes, never under `kcal_min`. With an eating disorder, illness, pregnancy or doctor's diet, cut nothing and don't bring up calories. |
| `protein_below_goal` | warns | Days of three or more meals, all with dishes, average too little protein for building muscle. | Pick dishes with more protein. |
| `dish_repeated` | warns | A dish is planned more often than the limit. | Swap some of its meals, unless the user wants it that often. |
| `ingredient_unresolved` | blocks | An ingredient text isn't known. | Use one of the offered names. If none fits, declare it under `new_ingredients`, or `new_ingredient` for `record_inventory`. It stays private to the user until reviewed, and its category decides how the food rules and the stock treat it, so choose it with care. |
| `dish_exists` | warns | A new dish has the name of one in the library. | Use that `dish_id`, unless this one is meant to differ; then a clearer name helps. |
| `not_prepared` | blocks | A prep recipe makes something that isn't of category prepared. | Name what it makes as its own prepared ingredient, such as "cooked tomato sauce". |
| `invalid_recipe` | blocks | A prep recipe can't be saved, for instance because it uses what it makes. | Fix what the message says. |
| `plans_overlap` | blocks | Another plan covers some of these days. | Set `plan_id` to change that plan, or pick other days. |
| `amount_implausible` | blocks | An amount, or the total over the plan, is absurdly large. | Check `quantity`, `unit` and `servings`. |
| `amount_not_convertible` | blocks | The amount's unit can't be turned into the ingredient's, such as pieces into grams. | Give it in the unit the message names; ask the user if you can't tell. |
| `invalid_inventory_event` | blocks | A change to the inventory makes no sense, such as buying something that is cooked. | Fix what the message says. |
