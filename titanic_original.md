# The original Titanic

|-------------------|------|
| datatype          | csv  |
| number of columns | 14   |
| number of rows    | 1309 |

This version of the Titanic is quite similar to the one shared by Kaggle for the
[learning from disaster](https://www.kaggle.com/competitions/titanic)
competition. However, it has a few additional columns and a complete “survived”
column — which might be quite helpful if you want to achieve a perfect score in
the competition. 😈

Import the table with this link:

```
https://raw.githubusercontent.com/novalinq/opendata/main/datasets/titanic/titanic_original/titanic.csv
```

## Attributes

`pclass`: This column indicates the passenger class, which can be 1st, 2nd, or 3rd class. It’s represented by a numeric value ranging from 1 to 3.

---

`survived`: This column shows whether the passenger survived the disaster. It’s represented by a value of `0` for **no** and `1` for **yes**.

---

`name`: This column contains the passenger’s full name, including their title, first names, family names, and maiden names (for married women). The name format follows a specific pattern: `<title>. <lastname>, <first names> (<maiden name>)`.

---

`sex`: This column indicates the passenger’s gender, which can be either `female` or `male`.

---

`age`: This column represents the passenger’s age in years. However, approximately 21% of the values are missing.

---

`sibsp`: This column counts the number of siblings and spouses aboard Titanic.

---

`parch`: This column counts the number of parents and children aboard Titanic.

---

`ticket`: This column represents the passenger’s ticket number. It’s important to note that multiple passengers could have traveled on the same ticket, so ticket:passenger is one to many.

---

`fare`: This column shows the fare paid by the passenger in 1912 Great British Pounds.

---

`cabin`: This column provides the cabin number associated with the passenger’s ticket. It’s worth mentioning that multiple cabin numbers could have been booked on the same ticket. However, most cabin numbers (roughly 80%) are unknown.

---

`embarked`: This column indicates the first letter of the port of embarkation (departure). It can be either `S` for *Southampton, England*, `C` for *Cherbourg, France*, or `Q` for *Queenstown, Ireland*. However, Queenstown is now known as *Cobh*.

---

`boat`: This column lists the lifeboat number that the passenger was on. If there are uncertainties or if passengers switched lifeboats during the evacuation, multiple numbers may be listed.

---

`body`: This column provides the body number of recovered and identified passengers.

---

`home.dest`: This column presents an inconsistent value, either showing the passenger’s home town or destination.
