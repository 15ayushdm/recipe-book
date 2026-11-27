# Recipe Book

Family recipes as a single self-contained page: checkable ingredients and steps,
and a batch multiplier that rewrites every quantity (fractions and all).

**Live site:** https://15ayushdm.github.io/recipe-book/

## What's here

`index.html` is the whole site. No build step, no dependencies beyond Google Fonts.
Open it locally or serve the folder:

```sh
python3 -m http.server 8000
```

## Recipes

Curry Paste (easy / fancy finish) · Rajma · Egg Curry · Palak Paneer ·
Cauliflower Curry · Baigan Bharta · Chana Masala · Aloo Gobhi · Masala Bhindi ·
Green Beans · Quinoa with Mixed Vegetables · Cilantro Chutney · Mint Cilantro Chutney

The four curry-paste recipes show how much paste the current batch needs.
Checkmarks and batch size are stored per browser in `localStorage`.
