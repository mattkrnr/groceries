# Groceries

Shared recipes and one grocery list for the household.

- Save recipes with ingredients (amount, unit, category).
- Tap a meal to add all its ingredients to the list. Each meal gets its own color tint; ingredients shared by several meals merge into one line with both tints, a ×2 badge and what each one needs.
- The list is grouped by category (produce, meat, dairy…). Categories are guessed and the app remembers your corrections.
- Add any item by hand, tap ⋯ to edit its name, amount or category, remove items, check things off live while someone else shops.
- Sign in with an email link; invite people from the Household tab.

Single `index.html`, hosted on GitHub Pages. Data lives in the WheelOfWhimsy Supabase project (`grocery_*` tables, row-level security per household).
