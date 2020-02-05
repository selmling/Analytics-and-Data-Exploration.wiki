1. convert xlsx to csv:

```bash
  for /r %%v in (*.xlsx) do ssconvert "%%v" "%%vx.csv"
```
2. compile all .csvs

```bash
grep -H "[A-Za-z0-9]" *.csv | cut -d, -f1-5 | sed "s|:|,|" > all.csv
```