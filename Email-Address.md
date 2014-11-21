### Corrupted email check (mistyped domains, spaces, etc.)

Filter by regex
```
^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}$
```
Star rows, then facet by unstarred to see false emails. 


### Eliminating common domains

Filter by regex
```
gmail|yahoo|hotmail|aol|aim|nifty|outlook|orange|facebook|linkedin|ymail|me
```


