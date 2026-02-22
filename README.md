# 📊 STUDY OF PANDAS LIBRARY 🐼  

---

## 📌 Aim  
To study and implement various functions of the Pandas library in Python.

---

## 📖 Introduction  

Pandas is an open-source Python library used for:

✔ Data manipulation  
✔ Data analysis  
✔ Handling structured data  
✔ Working with tables (DataFrames)  
✔ Statistical analysis  

It is widely used in Data Science and Machine Learning 🚀

---

# 🔹 1️⃣ Importing Pandas  

```python
import pandas as pd
```

---

# 🔹 2️⃣ Pandas Series  

A Series is a one-dimensional labeled array.

```python
import pandas as pd

s = pd.Series([10, 20, 30, 40])
print(s)
```

---

# 🔹 3️⃣ Creating a DataFrame  

A DataFrame is a two-dimensional table (rows & columns).

```python
data = {
    "Name": ["A", "B", "C"],
    "Marks": [85, 90, 78]
}

df = pd.DataFrame(data)
print(df)
```

---

# 🔹 4️⃣ Viewing Data  

```python
df.head()   # First 5 rows
df.tail()   # Last 5 rows
```

---

# 🔹 5️⃣ Structure of DataFrame  

```python
df.shape     # Rows and Columns
df.ndim      # Number of dimensions
df.size      # Total elements
df.columns   # Column names
df.dtypes    # Data types
```

---

# 🔹 6️⃣ Accessing Data  

## 🔸 Access Column

```python
df["Name"]
df["Marks"]
```

## 🔸 Access Row

```python
df.loc[1]
```

---

# 🔹 7️⃣ Modifying Data  

## 🔸 Add Column

```python
df["Grade"] = ["First Class", "Distinction", "Second Class"]
```

## 🔸 Update Value

```python
df.loc[0, "Marks"] = 88
```

## 🔸 Drop Column

```python
df.drop("Grade", axis=1, inplace=True)
```

---

# 🔹 8️⃣ Statistical Functions 📈  

```python
df["Marks"].mean()
df["Marks"].median()
df["Marks"].mode()
df["Marks"].min()
df["Marks"].max()
```

---

# 🔹 9️⃣ Filtering Data 🔎  

Display students scoring more than 80:

```python
df[df["Marks"] > 80]
```

---

# 🚀 Advantages of Pandas  

✔ Easy data handling  
✔ Fast and efficient  
✔ Built-in statistical tools  
✔ Supports CSV, Excel, SQL files  
✔ Powerful filtering & grouping  

---

# 🎯 Conclusion  

Pandas is an essential library for data analysis in Python.  
It simplifies data handling, cleaning, and analysis efficiently 💻✨  

Mastering Pandas is important for Data Science and Machine Learning 📊🔥
