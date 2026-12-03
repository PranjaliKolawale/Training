<details>
  <summary><h1>Pandas</h1></summary>

  <details>
  <summary><h3>1. Introduction to Pandas</h3></summary>
    Pandas (stands for Python Data Analysis) is an open-source software library designed for data manipulation and analysis.
    Built on top of NumPy, efficiently manages large datasets, offering tools for data cleaning, transformation and analysis.
    Seamlessly integrates with other Python libraries like NumPy, Matplotlib and scikit-learn.
    Revolves around two primary Data structures: Series (1D) and DataFrame (2D)
    Provides methods like .dropna() and .fillna() to handle missing values seamlessly

    <b>What is Pandas Used for?</b>
    Reading and writing data from various file formats like CSV, Excel and SQL databases.
    Cleaning and preparing data (handling missing values, filtering, removing duplicates).
    Merging, joining, and reshaping datasets.
    Performing statistical analysis and descriptive statistics.
    Visualizing data quickly.
  </details>

  <details>
  <summary><h3>2. Pandas Series</h3></summary>
    A Series is a one-dimensional labeled array capable of holding any data type (integers, strings, floating-point numbers, Python objects,  etc.). It’s similar to a column in a spreadsheet or a database table.<br>
    1. Creating a Series
    ```
    ser = pd.Series()
    ```
  </details>

  <details>
  <summary><h3>3. Pandas DataFrame</h3></summary>
     A DataFrame can be created using various data structures like lists, dictionaries, NumPy arrays etc. <br>
    1. Creating a DataFrame
    ```
    df = pd.DataFrame()
    ```
  </details>

  <details>
  <summary><h3>4. Reading File(CSV, JSON)</h3></summary>
    
    ```
    df = pd.read_csv("netflix_titles.csv")
    df = pd.read_json("netflix_titles.json")
    ```

  </details>

  <details>
  <summary><h3>5. Data Selection and Indexing</h3></summary>
    1. Selecting Columns<br>
    ```
    print(df[['title', 'type', 'release_year']])
    ```

    2. Select 5 Rows<br>
    iloc: Integer-position based selection
    ```
    print(df.iloc[0:5])
    ```

    3. Select row using index<br>
    loc: Label based selection
    ```
    print(df.loc[0])
    ```

    4. Based on particular condition<br>
    ```
    print(df[df['release_year'] > 2020])
    ```

    5. Selecting a multiple condition<br>
    ```
    print(df[(df['type'] == 'Movie') & (df['release_year'] > 2020)])
    ```
  </details>

  <details>
  <summary><h3>6. Data Cleaning</h3></summary>
    Data cleaning is an essential step in data preprocessing to ensure accuracy and consistency. 
    1. Checking Null Values
    ```
    df.isnull().sum()
    ```

    2. Fill Missing Values
    ```
    df['director'] = df['director'].fillna('Unknown')
    df['cast'] = df['cast'].fillna('Unknown')
    df['country'] = df['country'].fillna('Unknown')
    ```

    3. Remove Duplicate Values
    ```
    df = df.drop_duplicates()
    ```

    4. Rename Columns
    ```
    df.rename(columns={'show_id': 'ID'}, inplace=True)
    ```

  </details>

  <details>
  <summary><h3>7. Data Filtering and Sorting</h3></summary>
    1. Filters Condition
    ```
    print(df[df['type'] == 'Movie'])
    print(df[df['type'] == 'TV Show'])
    ```

    2. Sort Condition
    ```
    print(df.sort_values('release_year'))
    print(df.sort_values('title')) (It will sort alphabetically)
    ```
    
  </details>

  <details>
  <summary><h3>8. Grouping and Aggregation</h3></summary>
  </details>

  <details>
  <summary><h3>9. Data Analysis and Visualization</h3></summary>
  </details>
  <summary><h3></h3></summary>
</details>
