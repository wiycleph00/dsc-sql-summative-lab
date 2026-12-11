# SQL Summative Lab

SQL queries with SQLite and pandas, followed by an exploratory analysis of IMDB movie data.

## Part 1: Classic Models database (`data.sqlite`)

Queries written with `pd.read_sql` on a scale-model car company database:

| Step | Question | SQL techniques |
|---|---|---|
| 2 | Customers in California with a credit limit above 25,000 | `WHERE`, `CAST` (credit limit stored as text) |
| 3 | Non-US customers with "Collect" in their name | `LIKE '%Collect%'` |
| 4 | Average credit limit by US state | `GROUP BY`, `AVG` |
| 5 | Top 10 customers by total payments | `JOIN`, `SUM`, `ORDER BY`, `LIMIT` |
| 6 | Customers who bought a product at least 10 times | multiple `JOIN`, `GROUP BY`, `HAVING` |
| 7 | Number of products vs. quantity ordered by product line | `COUNT(DISTINCT)`, `SUM` |
| 8 | Employees in offices with fewer than 5 employees, with their supervisor | subquery in `WHERE`, self `LEFT JOIN` |

![Average credit limit by state](images/credit_limit_by_state.png)

![Top 10 customers](images/top_customers.png)

![Product lines](images/product_lines.png)

The number of distinct products in a product line and the total quantity ordered are almost perfectly correlated (r = 1.00): product lines with more products sell more units.

## Part 2: IMDB movies 2010–2019 (`im.db`)

**Business question:** which movie genres get the best audience ratings?

### Data cleaning
- Removed movies with a start year after 2019 (1,063 movies, up to 2115).
- Kept only movies with a rating (51% of 2010–2019 movies are rated) and genres information.
- Split the multi-genre column so that each movie appears once for each of its genres.
- Kept movies with at least 1,000 votes and genres with at least 50 movies, so that the averages are reliable.

### Results
![Average rating by genre](images/genre_ratings.png)

![Votes vs rating by genre](images/genre_votes_vs_rating.png)

- **Documentary** (7.27), **Biography** (6.96) and **Animation** (6.68) have the highest average ratings.
- **Horror** (5.28) and **Sci-Fi** (5.71) have the lowest.
- The best-rated genres are not the most popular: Documentary has a median of 2,259 votes, while Adventure has 8,641.5 votes with a lower rating (6.16).

## Files
- `SQLSummativeLab.ipynb`: all queries, visualizations and analysis
- `data.sqlite`, `im.db`: databases
- `images/`: database diagrams and charts used in this README
