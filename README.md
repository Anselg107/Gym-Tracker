# Gym Tracker

<img src="logo.svg" width="96" alt="Gym Tracker logo">

A dark, phone-friendly web app for losing fat and building lean muscle.

## What it does

- **Food:** search 8,961 foods, including 139 Indian dishes, type the grams, and see calories, protein, carbs, fat, fibre, sugar and sodium. Choose with or without added sugar, in teaspoons.
- **Targets:** daily calories and macros from weight, height, age and sex, for four goals: lose fat, lean build, maintain, build muscle. Also shows BMI and estimated body fat.
- **Gym:** workout plans, sets with kg and reps, your last session, and a rest timer.
- **Apple Watch and weight:** type in active calories, minutes and body weight. It does not sync with Apple Health.
- **Progress:** weight trend, the last 14 days of calories, and strength on each lift.
- **Notes backup:** save everything as a readable text file, and upload it to get the same data back.

## Run it

There is nothing to install or build. The page loads `foods.csv`, so open it through a web server, not by double-clicking the file:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

To put it online with GitHub Pages: **Settings > Pages > Deploy from a branch > main > / (root)**.

## Where data is kept

Your log is never part of this repository.

- **Opened from here or GitHub Pages:** saved in that browser, on that device only. Clearing browser data erases it, so save notes regularly.
- **Opened as a Claude artifact:** saved privately to your Claude account. Estimating food from a description or photo, and reading Watch screenshots, work only there.

To move data between the two, use **Targets > Your data > Save notes file**, then upload that file in the other one.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `foods.csv` | Nutrition per 100 g |
| `logo.svg`, `logo.png` | Logo |

## Sources

- Food values: USDA National Nutrient Database for Standard Reference, Release 28. The 33 rows with `tag` 2 (mostly Gulf and Arab dishes) and the 139 rows with `tag` 3 (Indian dishes) are estimates for typical recipes, not USDA or laboratory data.
- Calories: Mifflin-St Jeor formula. Body fat: US Navy tape method, or the Deurenberg formula from BMI.

These are estimates, not medical advice.
