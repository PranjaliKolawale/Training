<details>
  <summary><h1>Pandas</h1></summary>

<details> <summary><h3>1. Introduction to Pandas</h3></summary>

##### What is Pandas?

Pandas (Python Data Analysis Library) is an open-source Python library used for data manipulation and analysis.

- Built on top of NumPy, it efficiently handles structured data.
- Provides tools for data cleaning, transformation, and analysis.
- Integrates with libraries like NumPy, Matplotlib, and Scikit-learn.
- Revolves around two primary data structures: **Series (1D)** and **DataFrame (2D)**.
- Provides methods like `dropna()` and `fillna()` to handle missing values.

##### What is Pandas Used For?

- Reading and writing data in formats like CSV, Excel, JSON, and SQL databases.
- Cleaning and preparing data by handling missing values and duplicates.
- Filtering, sorting, and manipulating datasets.
- Merging, joining, and reshaping datasets.
- Performing statistical analysis and descriptive statistics.
- Creating data visualizations.

</details>


<details> <summary><h3>2. Pandas Series</h3></summary>

A Series is a one-dimensional labeled array capable of holding data of different types, such as integers, strings, floating-point numbers, and Python objects. It is similar to a single column in a spreadsheet or database table.

Creating a Series
```
import pandas as pd

ser = pd.Series([10, 20, 30, 40, 50])
print(ser)
```
</details>

<details> <summary><h3>3. Pandas DataFrame</h3></summary>

A DataFrame is a two-dimensional labeled data structure consisting of rows and columns. It can be created using various data structures such as lists, dictionaries, NumPy arrays, etc. It is similar to a table in Excel or a database.

Creating a DataFrame
```
import pandas as pd

data = {
    'Name': ['Rahul', 'Priya', 'Amit'],
    'Age': [22, 24, 21],
    'City': ['Pune', 'Mumbai', 'Delhi']
}

df = pd.DataFrame(data)
print(df)
```
</details>

<details> <summary><h3>4. Reading and Writing Files (CSV, JSON)</h3></summary>

Pandas provides built-in functions to read data from CSV and JSON files and save DataFrames into these formats.

##### 1. Reading CSV File

```python
df = pd.read_csv("netflix_titles.csv")
print(df)
```

##### 2. Reading JSON File

```python
df = pd.read_json("netflix_titles.json")
print(df)
```

</details>


<details><summary><h3>5. Data Selection and Indexing</h3></summary>
  
##### 1. Selecting Columns
    ```
    print(df[['title', 'type', 'release_year']])
    ```

##### 2. Select 5 Rows
    iloc: Integer-position based selection
    ```
    print(df.iloc[0:5])
    ```

##### 3. Select row using index
    loc: Label based selection
    ```
    print(df.loc[0])
    ```

##### 4. Based on particular condition<br>
    ```
    print(df[df['release_year'] > 2020])
    ```

##### 5. Selecting a multiple condition<br>
    ```
    print(df[(df['type'] == 'Movie') & (df['release_year'] > 2020)])
    ```
  </details>

<details><summary><h3>6. Data Cleaning</h3></summary>
    Data cleaning is an essential step in data preprocessing to ensure accuracy and consistency.
  
##### 1. Checking Null Values
    ```
    df.isnull().sum()
    ```

##### 2. Fill Missing Values
    ```
    df['director'] = df['director'].fillna('Unknown')
    df['cast'] = df['cast'].fillna('Unknown')
    df['country'] = df['country'].fillna('Unknown')
    ```

##### 3. Remove Duplicate Values
    ```
    df = df.drop_duplicates()
    ```

##### 4. Rename Columns
    ```
    df.rename(columns={'show_id': 'ID'}, inplace=True)
    ```

  </details>

  <details><summary><h3>7. Data Filtering and Sorting</h3></summary>
    
##### 1. Filters Condition
    ```
    print(df[df['type'] == 'Movie'])
    print(df[df['type'] == 'TV Show'])
    ```

##### 2. Sort Condition
    ```
    print(df.sort_values('release_year'))
    print(df.sort_values('title')) (It will sort alphabetically)
    ```
    
  </details>

  <details>
  <summary><h3>8. Grouping and Aggregation</h3></summary>

##### 1. Group by Type
    ```
    df.groupby('type').size()
    ```

##### 2. Count Movies and TV Shows
    ```
    df['type'].value_counts()
    ```

##### 3. Count Titles by Rating
    ```
    df.groupby('rating').size()
    ```
  </details>

<details><summary><h3>9. Data Analysis and Visualization</h3></summary>
Pandas are the most popular python library that is used for data analysis. It provides highly optimized performance with back-end source code purely written in C or Python. 

##### 1. Count Movies and TV Shows
```
df['type'].value_counts().plot(kind='bar', title='Movies vs TV Shows')
```

##### 2. Rating Distribution
```
df['rating'].value_counts().plot(
    kind='bar',
    title='Netflix Ratings Distribution'
)
```
  </details>
</details>
