# Fake Price Detector

`analyze_price(asin)` returns the verdict, the score and the reasons for one product, read from `scored_prices.csv`.

## Files

- `detector.py`: the `analyze_price(asin)` function.
- `scored_prices.csv`: the prices after scoring. It has to stay next to `detector.py`.
- `fake_price_model.joblib`: the trained models, needed only to refresh the scores.

## Usage

```python
from detector import analyze_price
r = analyze_price("B0HNH8LJ8J")
```

## What the result looks like

- `asin`
- `label`: normal / watch / suspicious / insufficient_history / not_found
- `fake_score`: a number from 0 to 1 (None when the label is not_found)
- `reasons`: a list of text reasons (in Arabic)
- `price_stats`: {min, max, last}
- `history`: a DataFrame with SnapshotDate, Price, OldPrice
- `note`: a note that the result is a probability

## Streamlit example

```python
import streamlit as st
from detector import analyze_price

asin = st.text_input("Enter ASIN")
if asin:
    r = analyze_price(asin)
    st.metric("Fake Price Score", r["fake_score"])
    st.write("Verdict:", r["label"])
    for x in r["reasons"]:
        st.warning(x)
    if r["history"] is not None:
        st.line_chart(r["history"].set_index("SnapshotDate")["Price"])
    st.caption(r["note"])
```
