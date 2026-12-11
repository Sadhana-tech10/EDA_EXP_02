## Exp 2 - Netflix Shows & Movies
## Name: Sadhana R
## Reg No: 212225240129

**Aim**

To analyze Netflix dataset and compare movies vs TV shows, top producing countries, and release year trends.

**Procedure / Algorithm**

  1)Load dataset (netflix_titles.csv).
  2)Count movies vs TV shows.
  3)Group by country → top contributors.
  4)Create pivot table (release year vs type).
  5)Visualize with bar & line charts.

**Program**
## Q1. Load and Explore the Dataset
```
import pandas as pd

# Load Dataset
df = pd.read_csv(
    "https://raw.githubusercontent.com/allenkong221/netflix-titles-dataset/main/netflix_titles.csv"
)

# First 5 rows
print("First 5 rows:")
print(df.head())

# Last 5 rows
print("Last 5 rows:")
print(df.tail())

# Shape
print("Shape:", df.shape)
print("Rows:", df.shape[0])
print("Columns:", df.shape[1])

# Column names
print("Column Names: ")
print(df.columns)

# Data types
print("Data Types: ")
print(df.dtypes)

# Dataset information
print("Dataset Information: ")
df.info()

# Statistical summary
print("Statistical Summary: ")
print(df.describe())
```

## Q2. Analyze Missing Values
```
# Identify missing values
print("Missing Values:")
print(df.isnull().sum())

# Missing value percentages
print("Missing Value Percentage:")
print((df.isnull().sum() / len(df)) * 100)

# Create another DataFrame by dropping missing
# director and country values
df_drop = df.dropna(
    subset=['director', 'country']
)

print("DataFrame after dropping missing values:")
print(df_drop.head())

# Fill missing values
df['director'] = df['director'].fillna('Unknown')
df['country'] = df['country'].fillna('Unknown')
df['cast'] = df['cast'].fillna('Unknown')
df['rating'] = df['rating'].fillna('Unknown')

# Check missing values after filling
print("Missing Values After Filling:")
print(df.isnull().sum())
```

## Q3. Perform Data Indexing and Selection
```
# Select title, country and release year
print(df[['title', 'country', 'release_year']])

# Retrieve rows from index 100 to 120
print(df.loc[100:120])

# Label-based indexing
print(df.loc[100:110, ['title', 'country']])

# Position-based indexing
print(df.iloc[100:121, 0:5])

# Movies
movies = df.loc[df['type'] == 'Movie']
print(movies.head())

# TV Shows
tv_shows = df.loc[df['type'] == 'TV Show']
print(tv_shows.head())

# Movies released after 2018
print(
    df.loc[
        (df['type'] == 'Movie') &
        (df['release_year'] > 2018),
        ['title', 'release_year']
    ]
)

# Titles produced in India
print(
    df.loc[
        df['country'].str.contains('India', na=False),
        ['title', 'country']
    ]
)

# TV Shows from United States
print(
    df.loc[
        (df['type'] == 'TV Show') &
        (df['country'].str.contains('United States', na=False)),
        ['title', 'country']
    ]
)
```

## Q4. Create New Columns
```
# Create Movie Age column
df['Movie Age'] = 2026 - df['release_year']

# Create Is Recent Content column
df['Is Recent Content'] = df['release_year'] > 2018

# Display new columns
print(
    df[
        ['title', 'release_year',
         'Movie Age', 'Is Recent Content']
    ].head()
)

# Average Movie Age
print("Average Movie Age:", df['Movie Age'].mean())

# Oldest content
oldest_index = df['release_year'].idxmin()

print(
    "Oldest Content:",
    df.loc[oldest_index, ['title', 'release_year']]
)

# Newest content
newest_index = df['release_year'].idxmax()

print(
    "Newest Content:",
    df.loc[newest_index, ['title', 'release_year']]
)
```

## Q5. Perform DataFrame Sorting and Ranking
```
# Sort by release year in ascending order
ascending = df.sort_values(
    by='release_year',
    ascending=True
)

print("Ascending Order:")
print(ascending[['title', 'release_year']].head(10))

# Sort by release year in descending order
descending = df.sort_values(
    by='release_year',
    ascending=False
)

print("Descending Order:")
print(descending[['title', 'release_year']].head(10))

# Top 10 most recently released titles
print("Top 10 Recent Titles:")
print(
    df.nlargest(10, 'release_year')[
        ['title', 'release_year']
    ]
)

# Top 10 oldest titles
print("Top 10 Oldest Titles:")
print(
    df.nsmallest(10, 'release_year')[
        ['title', 'release_year']
    ]
)
```

## Q6. Analyze Duplicate Records
```
# Identify duplicate records
print("Duplicate Records:")
print(df.duplicated())

# Count duplicate rows
print("Number of Duplicate Rows:", df.duplicated().sum())

# Display duplicate rows
print(df[df.duplicated()])

# Remove duplicate records
df_unique = df.drop_duplicates()

# Display new DataFrame
print("DataFrame After Removing Duplicates:")
print(df_unique.head())

# New shape
print("Original Shape:", df.shape)
print("New Shape:", df_unique.shape)
```

## Q7. Combine DataFrames
```
# Separate Movies and TV Shows
movies = df[df['type'] == 'Movie']
tv_shows = df[df['type'] == 'TV Show']

# Concatenate Movies and TV Shows
combined_df = pd.concat(
    [movies, tv_shows]
)

print("Combined DataFrame:")
print(combined_df.head())

# Create Title and Director DataFrame
title_director = df[['title', 'director']]

# Create Title and Country DataFrame
title_country = df[['title', 'country']]

# Merge using title column
merged_df = pd.merge(
    title_director,
    title_country,
    on='title'
)

print("Merged DataFrame:")
print(merged_df.head())
```

## Q8. Perform Basic Statistical Analysis
```
# Minimum release year
print("Minimum:", df['release_year'].min())

# Maximum release year
print("Maximum:", df['release_year'].max())

# Mean
print("Mean:", df['release_year'].mean())

# Median
print("Median:", df['release_year'].median())

# Standard Deviation
print("Standard Deviation:", df['release_year'].std())

# Distribution based on release year
print("Release Year Distribution:")
print(df['release_year'].value_counts().sort_index())
```

## Q9. Cast Analysis using GroupBy
```
# Extract individual actor names
cast_data = (
    df[df['cast'] != 'Unknown']['cast']
    .str.split(',')
    .explode()
    .str.strip()
)

# Create DataFrame
cast_df = pd.DataFrame({
    'Actor': cast_data
})

# Count titles for each actor
actor_count = (
    cast_df.groupby('Actor')['Actor']
    .count()
    .sort_values(ascending=False)
)

# Top 10 actors
print("Top 10 Actors:")
print(actor_count.head(10))
```

## Q10. Duration Analysis using GroupBy and Pivot Table
```
# Extract movie runtime
df['Movie Runtime'] = pd.to_numeric(
    df['duration'].str.extract(r'(\d+)')[0].where(df['type'] == 'Movie'),
    errors='coerce'
)

# Extract TV Show seasons
df['Seasons'] = pd.to_numeric(
    df['duration'].str.extract(r'(\d+)')[0].where(df['type'] == 'TV Show'),
    errors='coerce'
)

# Separate Movies and TV Shows
movies = df[df['type'] == 'Movie']
tv_shows = df[df['type'] == 'TV Show']

# Movie runtime descriptive statistics
print("Movie Runtime Statistics:")
print(movies['Movie Runtime'].describe())

# Mean, Median, Minimum and Maximum
print("Mean:", movies['Movie Runtime'].mean())
print("Median:", movies['Movie Runtime'].median())
print("Minimum:", movies['Movie Runtime'].min())
print("Maximum:", movies['Movie Runtime'].max())

# TV Shows based on number of seasons
print("TV Shows by Seasons:")
print(tv_shows['Seasons'].value_counts().sort_index())

# Group by seasons
print(
    tv_shows.groupby('Seasons')['title'].count()
)

# Calculate IQR
Q1 = movies['Movie Runtime'].quantile(0.25)
Q3 = movies['Movie Runtime'].quantile(0.75)

IQR = Q3 - Q1

print("Q1:", Q1)
print("Q3:", Q3)
print("IQR:", IQR)

# Identify outliers
lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

outliers = movies[
    (movies['Movie Runtime'] < lower) |
    (movies['Movie Runtime'] > upper)
]

print("Movie Runtime Outliers:")
print(outliers[['title', 'Movie Runtime']])

# Pivot table summarizing duration by type
pivot_duration = df.pivot_table(
    index='type',
    values=['Movie Runtime', 'Seasons'],
    aggfunc='mean'
)

print("Duration Pivot Table:")
print(pivot_duration)
```

## Q11. Country and Genre Analysis using GroupBy and Pivot Table
```
# Split countries into individual entries
country_data = (
    df[df['country'] != 'Unknown']
    .assign(country=lambda x: x['country'].str.split(','))
    .explode('country')
)

country_data['country'] = country_data['country'].str.strip()

# Top 10 countries
print("Top 10 Countries:")
print(country_data['country'].value_counts().head(10))

# Split genres into individual entries
genre_data = (
    df.assign(listed_in=df['listed_in'].str.split(','))
    .explode('listed_in')
)

genre_data['listed_in'] = genre_data['listed_in'].str.strip()

# Top 10 genres
print("Top 10 Genres:")
print(genre_data['listed_in'].value_counts().head(10))

# Group by genre
print("Genre-wise Content Count:")
print(
    genre_data.groupby('listed_in')['title']
    .count()
    .sort_values(ascending=False)
    .head(10)
)

# Pivot table comparing Movies and TV Shows across genres
pivot_genre = genre_data.pivot_table(
    index='listed_in',
    columns='type',
    values='title',
    aggfunc='count',
    fill_value=0
)

print("Genre Pivot Table:")
print(pivot_genre)
```

## Q12. Relationship Analysis using MultiIndex and Pivot Table
```
# Create MultiIndex using Country and Type
multi_df = df.set_index(['country', 'type'])

print("MultiIndex DataFrame:")
print(multi_df.head())

# Movies from India
print("Movies from India:")
print(multi_df.loc[('India', 'Movie')])

# TV Shows from United States
print("TV Shows from United States:")
print(multi_df.loc[('United States', 'TV Show')])

# Rating distribution across Movies and TV Shows
rating_distribution = (
    df.groupby(['type', 'rating'])['title']
    .count()
    .unstack(fill_value=0)
)

print("Rating Distribution:")
print(rating_distribution)

# Compare content types across rating categories
print("Content Type and Rating Comparison:")
print(
    df.groupby(['rating', 'type'])['title']
    .count()
    .unstack(fill_value=0)
)

# Pivot table: Country, Type and Rating
pivot_rating = df.pivot_table(
    index='country',
    columns=['type', 'rating'],
    values='show_id',
    aggfunc='count',
    fill_value=0
)

print("Country, Type and Rating Pivot Table:")
print(pivot_rating)

# Release-year-wise content distribution
pivot_year = df.pivot_table(
    index='release_year',
    columns='type',
    values='title',
    aggfunc='count',
    fill_value=0
)

print("Release Year-wise Content Distribution:")
print(pivot_year)

# Display using unstack
print("Release Year Distribution using GroupBy and Unstack:")
print(
    df.groupby(['release_year', 'type'])['title']
    .count()
    .unstack(fill_value=0)
)
```


**Ouptut**
## 1. Load and Explore the Dataset
<img width="1412" height="790" alt="image" src="https://github.com/user-attachments/assets/e34b7567-c290-43ae-9adc-2c2a8b261135" />
<img width="1408" height="827" alt="image" src="https://github.com/user-attachments/assets/ef9d1c33-006f-4a65-8016-48b3db89478f" />
<img width="1421" height="798" alt="image" src="https://github.com/user-attachments/assets/5f6cbbcf-a923-4f2b-9d5b-e49ccd1a69f4" />

## 2. Analyze Missing Values
<img width="1401" height="816" alt="image" src="https://github.com/user-attachments/assets/a6463a20-2c8f-406e-8cc8-a31d1582c5e7" />
<img width="1432" height="837" alt="image" src="https://github.com/user-attachments/assets/fb15505f-8f9f-491c-8395-dcfa95b0c9a2" />

## 3. Perform Data Indexing and Selection
<img width="1497" height="842" alt="image" src="https://github.com/user-attachments/assets/eea0e236-c4c3-4154-b1d9-7ced9d7f550a" />
<img width="1397" height="841" alt="image" src="https://github.com/user-attachments/assets/0500768a-531a-46dd-a92c-be7df40a7322" />

## 4. Create New Columns
<img width="1278" height="427" alt="image" src="https://github.com/user-attachments/assets/d3c4f764-5cfa-4548-8cc1-c414f2cccd91" />

## 5. Perform DataFrame Sorting and Ranking
<img width="1388" height="832" alt="image" src="https://github.com/user-attachments/assets/fd1e421e-4ffe-4a27-bab3-60f2174bb8be" />

## 6. Analyze Duplicate Records
<img width="1392" height="840" alt="image" src="https://github.com/user-attachments/assets/135e1f12-ed9e-42e1-8c8f-95b8da27b188" />

## 7. Combine DataFrames
<img width="1405" height="843" alt="image" src="https://github.com/user-attachments/assets/4a633206-59f7-4231-80d7-1006a00d6625" />

## 8. Perform Basic Statistical Analysis
<img width="1426" height="420" alt="image" src="https://github.com/user-attachments/assets/6e88d325-c301-4543-80cf-409f31f1a254" />

## 9. Cast Analysis using GroupBy
<img width="1337" height="293" alt="image" src="https://github.com/user-attachments/assets/af1f6d6f-3100-441d-8f85-302c2ec66d64" />

## 10. Duration Analysis using GroupBy and Pivot Table
<img width="1452" height="837" alt="image" src="https://github.com/user-attachments/assets/6e2b99c9-f03a-4a90-9ead-b0a564cc5521" />

## 11. Country and Genre Analysis using GroupBy and Pivot Table
<img width="1360" height="811" alt="image" src="https://github.com/user-attachments/assets/0aab0ca4-a7d5-46f7-b0fe-17fae1a29213" />

## 12. Relationship Analysis using MultiIndex and Pivot Table
<img width="1357" height="842" alt="image" src="https://github.com/user-attachments/assets/52de01f9-e956-49ad-9422-3051c91d69ac" />

**Result**
The Netflix dataset was successfully explored, cleaned, processed and analyzed using Pandas functions. Various data manipulation, statistical analysis, grouping, sorting and pivot table techniques were applied to identify meaningful insights about Netflix Movies and TV Shows.
