# Writing a good draft

## Shape

A draft is the whole plan: its first day, its length, every event, and the new things those
events use.

- Times are local, without an offset.
- A meal has a dish (`dish_id` or `new_dish`) and `servings`, or only a `name` for food that
  isn't cooked from a recipe, such as eating out.
- Every `ref` under `new_dishes` and `new_prep_recipes` must be used by an event.
- Prefer dishes from the library. Write a new one only when you want something it doesn't have.
- A new dish needs complete steps and honest estimates of energy and macros per serving, because
  the user cooks from them and the checks count them.
- A recipe's amounts are for all its `servings`; the plan scales them to the meal's.

## Ingredients and units

Name the ingredient alone and in the singular or as usually sold: "onion", not "1 chopped
onion". Use the unit the ingredient is stocked in where you can: grams, millilitres or pieces.
Spoons and cups convert to those, but pieces never convert to weight, so "200 g of onion" can't
be matched against onions in stock. Use `to_taste` without a quantity for seasoning.

## Prep cooks

A prep cook makes a prepared ingredient ahead, such as a sauce, that later meals use. Its
recipe goes under `new_prep_recipes`, the meals' recipes list what it makes as an ingredient,
and the event's `quantity` is how much to make. Put it early enough to be finished, waiting
included, before the first meal that needs it, and make enough for all of them. Submit without
declaring what it makes, and add it to `new_ingredients` once `ingredient_unresolved` comes back
with no candidate that fits; the example shows the draft after that.

For plain leftovers, give the first meal the servings of both and make the second a meal with
only a `name` that starts with "Leftover", so it is found when the first one changes. The checks
can't count its energy or macros, so add them up yourself.

## Grocery trips

A trip buys what the meals and prep cooks after it lack. Put one before the first of them, and
another later in the span for fresh food. Fewer trips are kinder to the user.

## Example

A short, complete draft: a trip, a sauce made ahead, a meal that uses it, and a soup eaten
twice. Change the dates to the days you plan.

```json
{
  "time_zone": "Europe/Zurich",
  "starts_on": "2030-01-07",
  "days": 3,
  "events": [
    {"kind": "grocery", "starts_at": "2030-01-07T08:00:00"},
    {
      "kind": "prep",
      "starts_at": "2030-01-07T10:00:00",
      "new_prep_recipe": "sauce",
      "quantity": 4
    },
    {"kind": "meal", "starts_at": "2030-01-07T19:00:00", "new_dish": "pasta", "servings": 2},
    {"kind": "meal", "starts_at": "2030-01-08T19:00:00", "new_dish": "soup", "servings": 4},
    {"kind": "meal", "starts_at": "2030-01-09T19:00:00", "name": "Leftover lentil soup"}
  ],
  "new_dishes": [
    {
      "ref": "pasta",
      "name": "Spaghetti with tomato sauce",
      "kcal": 600,
      "protein_g": 22,
      "carbs_g": 95,
      "fat_g": 14,
      "recipes": [
        {
          "name": "Spaghetti with tomato sauce",
          "servings": 2,
          "steps": [
            {
              "text": "Boil the spaghetti in salted water, then drain.",
              "active_minutes": 3,
              "total_minutes": 15
            },
            {
              "text": "Warm the sauce, toss with the spaghetti and grate parmesan over it.",
              "active_minutes": 5,
              "total_minutes": 5,
              "depends_on": [1]
            }
          ],
          "ingredients": [
            {"name": "spaghetti", "quantity": 200, "unit": "g"},
            {"name": "cooked tomato sauce", "quantity": 2, "unit": "serving"},
            {"name": "parmesan", "quantity": 30, "unit": "g"},
            {"name": "salt", "quantity": null, "unit": "to_taste"}
          ]
        }
      ]
    },
    {
      "ref": "soup",
      "name": "Red lentil and spinach soup",
      "kcal": 450,
      "protein_g": 24,
      "carbs_g": 60,
      "fat_g": 10,
      "recipes": [
        {
          "name": "Red lentil and spinach soup",
          "servings": 4,
          "steps": [
            {
              "text": "Chop the onion and carrot and soften them in the oil with the cumin.",
              "active_minutes": 10,
              "total_minutes": 10
            },
            {
              "text": "Add the lentils and 1.5 l of water and simmer until soft.",
              "active_minutes": 2,
              "total_minutes": 25,
              "depends_on": [1]
            },
            {
              "text": "Stir in the spinach until it wilts and season.",
              "active_minutes": 3,
              "total_minutes": 3,
              "depends_on": [2]
            }
          ],
          "ingredients": [
            {"name": "red lentils", "quantity": 300, "unit": "g"},
            {"name": "onion", "quantity": 1, "unit": "piece"},
            {"name": "carrot", "quantity": 300, "unit": "g"},
            {"name": "spinach", "quantity": 200, "unit": "g"},
            {"name": "olive oil", "quantity": 2, "unit": "tbsp"},
            {"name": "cumin", "quantity": 2, "unit": "tsp"},
            {"name": "salt", "quantity": null, "unit": "to_taste"}
          ]
        }
      ]
    }
  ],
  "new_prep_recipes": [
    {
      "ref": "sauce",
      "name": "Tomato sauce for the week",
      "makes": "cooked tomato sauce",
      "makes_quantity": 4,
      "servings": 4,
      "steps": [
        {
          "text": "Chop the onion and garlic and soften them in the oil.",
          "active_minutes": 8,
          "total_minutes": 8
        },
        {
          "text": "Add the tomatoes and simmer, then season. Keep in the fridge.",
          "active_minutes": 4,
          "total_minutes": 30,
          "depends_on": [1]
        }
      ],
      "ingredients": [
        {"name": "chopped tomatoes", "quantity": 800, "unit": "g"},
        {"name": "onion", "quantity": 1, "unit": "piece"},
        {"name": "garlic", "quantity": 2, "unit": "clove"},
        {"name": "olive oil", "quantity": 2, "unit": "tbsp"},
        {"name": "salt", "quantity": null, "unit": "to_taste"}
      ]
    }
  ],
  "new_ingredients": [
    {"name": "cooked tomato sauce", "category": "prepared", "unit": "serving"}
  ]
}
```
