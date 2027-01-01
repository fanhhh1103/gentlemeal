# Why a blank pH and 0 g of fat can both be correct

A blank pH means the food library has no verified pH for that entry. A reported **0 g** of fat is a value you can display. In **GentleMeal: Acid Reflux & GERD**, these fields answer different questions.

## Check two entries

| Food | What the source or library supplies | What to show |
| --- | --- | --- |
| Drinking water | USDA FoodData Central lists **0 g** total lipid per **100 g** for tap water. The app has no verified pH for its water entry. | Keep **0 g** in the fat column. Label pH **Unverified**. |
| Coffee and cold brew | The library has a coffee note for both. Neither entry has a verified pH. | Show the notes. Leave both pH values unranked. |

To reproduce the water check, open [USDA FoodData Central, FDC 173647](https://fdc.nal.usda.gov/food-search/?query=173647). Select **SR Legacy Foods**, open **Beverages, water, tap, drinking** and read **Total lipid (fat)** for **100 g**. USDA supplies the nutrient figure. The missing pH describes the app’s record. It says nothing about the acidity of your tap water.

For the second check, compare the [coffee, cold brew and decaf notes](https://dailybrim.com/gentlemeal/coffee-acid-reflux/). A missing value provides no basis for calling one drink less acidic.

## Try the display rule

This small JavaScript example runs in Node.js. It tests the display decision without opening the app.

```js
const assert = require('node:assert/strict')
const show = (value, unit) => Number.isFinite(value) ? String(value) + unit : 'Unverified'

const water = { fatPer100g: 0, ph: null }
assert.equal(show(water.fatPer100g, ' g'), '0 g')
assert.equal(show(water.ph, ''), 'Unverified')
assert.equal(show(undefined, ''), 'Unverified')
assert.equal(show('', ''), 'Unverified')
```

Use a separate display path for a published range. For example, the [tomato paste and purée table](https://dailybrim.com/gentlemeal/tomato-paste-vs-puree-ph/) preserves both endpoints. The [cucumber and pickle table](https://dailybrim.com/gentlemeal/pickles-vs-cucumbers-ph/) keeps preparation labels separate too. Each links to the [Kansas State University Extension chart](https://cottonwood.k-state.edu/documents/fcs-docs/pH%20chart.pdf) and lists the PDF page for every row.

[How the food library handles missing data](methodology.md) · General food information only. Individual responses vary.
