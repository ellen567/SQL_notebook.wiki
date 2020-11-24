## 01 Selecting columns
> In SQL, keywords are not case-sensitive. BUT it's good practice to make SQL keywords uppercase to distinguish them from other parts of your query, like column and table names.
- `SELECT * FROM table_names`
- SELECT DISTINCT : select **unique** values in a certain column
```sql
SELECT SELECT DISTINCT country
FROM films;
```
- COUNT : return the number of rows in one or more cols
     - `COUNT(*)` tells you how many rows are in a table. However, if you want to count the number of non-missing values in a particular column, you can call `COUNT` on just that column.
```sql
SELECT COUNT(DISTINCT(country))
FROM films;
```

## 02 Filtering rows
- WHERE
- WHERE AND , WHERE OR
    - Be sure to enclose individual clauses in parentheses when combining 'AND' & 'OR'
```sql
SELECT title, release_year
FROM films
WHERE (release_year >= 1990 AND release_year < 2000)
AND (language = 'French' OR language = 'Spanish') 
AND gross > 2000000;
```
- BETWEEN 
```sql
SELECT title, release_year
FROM films
WHERE release_year BETWEEN 1990 AND 2000;
```
- WHERE IN (inclusive)
```sql
SELECT title, release_year
FROM films
WHERE release_year IN (1990, 2000)
AND duration > 120;
```
- IS NULL, IS NOT NULL
- LIKE, NOT LIKE
    - `LIKE 'Data%'` % matches 0/1/many characters
    - `LIKE 'DataC_mp'` _ matches a single character