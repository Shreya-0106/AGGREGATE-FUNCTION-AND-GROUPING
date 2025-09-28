# AGGREGATE-FUNCTION-AND-GROUPING
Create and populate a sample Sales table
CREATE TABLE Sales (
    SaleID INTEGER PRIMARY KEY,
    Region TEXT,
    SalesPerson TEXT,
    Amount INTEGER
);

-- Insert sample sales data
INSERT INTO Sales (SaleID, Region, SalesPerson, Amount) VALUES (1, 'North', 'Alice', 100);
INSERT INTO Sales (SaleID, Region, SalesPerson, Amount) VALUES (2, 'South', 'Bob', 150);
INSERT INTO Sales (SaleID, Region, SalesPerson, Amount) VALUES (3, 'North', 'Alice', 200);
INSERT INTO Sales (SaleID, Region, SalesPerson, Amount) VALUES (4, 'East', 'Charlie', 250);
INSERT INTO Sales (SaleID, Region, SalesPerson, Amount) VALUES (5, 'South', 'David', 300);

-- Calculate total sales amount by Region
SELECT Region, SUM(Amount) AS TotalSales
FROM Sales
GROUP BY Region;

-- Count number of sales by SalesPerson
SELECT SalesPerson, COUNT(*) AS NumberOfSales
FROM Sales
GROUP BY SalesPerson;

-- Calculate average sales amount by Region, filtering regions with average sales > 150
SELECT Region, AVG(Amount) AS AvgSales
FROM Sales
GROUP BY Region
HAVING AVG(Amount) > 150;

Output:

+--------+------------+
| Region | TotalSales |
+--------+------------+
| North  |        300 |
| South  |        450 |
| East   |        250 |
+--------+------------+
+-------------+---------------+
| SalesPerson | NumberOfSales |
+-------------+---------------+
| Alice       |             2 |
| Bob         |             1 |
| Charlie     |             1 |
| David       |             1 |
+-------------+---------------+
+--------+----------+
| Region | AvgSales |
+--------+----------+
| South  | 225.0000 |
| East   | 250.0000 |
+--------+----------+




