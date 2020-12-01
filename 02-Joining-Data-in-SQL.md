## 01 INNER JOIN
- KEYWORD : `INNER JOIN` & `ON`
- JOIN two or more tables, ON one or more conditions(`AND`)
- Use alias to save time
```sql
-- 6. Select fields
SELECT c.code, name, region, e.year, fertility_rate, unemployment_rate
  -- 1. From countries (alias as c)
  FROM countries AS c
  -- 2. Join to populations (as p)
  INNER JOIN populations AS p
    -- 3. Match on country code
    ON c.code = p.country_code
  -- 4. Join to economies (as e)
  INNER JOIN economies AS e
    -- 5. Match on country code and year
    ON c.code = e.code AND p.year = e.year;
```
### INNER JOIN via USING
- When the key fields in the two tables share the same name, we can use `USING ()` instead on `ON`.
```sql
-- 4. Select fields
SELECT c.name AS country,
      continent, l.name as language, official
  -- 1. From countries (alias as c)
  FROM countries AS c
  -- 2. Join to languages (as l)
  INNER JOIN languages AS l
    -- 3. Match using code
    USING (code);
```
### Self-join
- Compare values in a field to other values of the same field from within the same table.
- In the following exercise, compare population in 2010 with that in 2015 (in the same table).
```sql
SELECT p1.country_code,
       p1.size AS size2010, 
       p2.size AS size2015,
       -- 1. calculate growth_perc
       ((p2.size - p1.size)/p1.size * 100.0) AS growth_perc
-- 2. From populations (alias as p1)
FROM populations AS p1
  -- 3. Join to itself (alias as p2)
  INNER JOIN populations AS p2
    -- 4. Match on country code
    ON p1.country_code = p2.country_code
        -- 5. and year (with calculation)
        AND p1.year = p2.year - 5;
```

### CASE WHEN AND THEN
- multiple if-then-else statement
- Often it's useful to look at a numerical field not as raw data, but instead as being in different categories or groups.
- `INTO` to create a new table
```python3
SELECT country_code, size,
  CASE WHEN size > 50000000
            THEN 'large'
       WHEN size > 1000000
            THEN 'medium'
       ELSE 'small' END
       AS popsize_group
INTO pop_plus       
FROM populations
WHERE year = 2015;
```

## 02 OUTER JOINs and CROSS JOINs
- LEFT & RIGHT JOIN
- FULL JOIN
- CROSS JOIN
    - All possible combination of the two tables.
    - A CROSS JOIN clause allows you to produce a Cartesian Product of rows in two or more tables.
    - Do not use `ON` or `USING`
```sql
SELECT select_list
FROM T1
CROSS JOIN T2;
```