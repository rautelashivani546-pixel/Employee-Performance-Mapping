-- Retail Analytics: Predicting Customer Responses and Optimizing Promotions
-- Dialect: MySQL 8.0
-- Dataset: marketing_campaign.csv (2,240 rows; 24 missing Income values)
-- Import the CSV into retail_data.marketing_campaign_raw using your SQL client/import wizard.
-- Source date strings are expected as dd-mm-yyyy; parse with STR_TO_DATE.

CREATE DATABASE IF NOT EXISTS retail_data;
USE retail_data;

-- Create the table before importing. Keep Income nullable.
DROP TABLE IF EXISTS marketing_campaign_raw;
CREATE TABLE marketing_campaign_raw (
  ID INT PRIMARY KEY,
  Year_Birth INT,
  Education VARCHAR(50),
  Marital_Status VARCHAR(50),
  Income DECIMAL(12,2) NULL,
  Kidhome INT,
  Teenhome INT,
  Dt_Customer DATE,
  Recency INT,
  MntWines INT,
  MntFruits INT,
  MntMeatProducts INT,
  MntFishProducts INT,
  MntSweetProducts INT,
  MntGoldProds INT,
  NumDealsPurchases INT,
  NumWebPurchases INT,
  NumCatalogPurchases INT,
  NumStorePurchases INT,
  NumWebVisitsMonth INT,
  AcceptedCmp3 TINYINT,
  AcceptedCmp4 TINYINT,
  AcceptedCmp5 TINYINT,
  AcceptedCmp1 TINYINT,
  AcceptedCmp2 TINYINT,
  Complain TINYINT,
  Z_CostContact INT,
  Z_Revenue INT,
  Response TINYINT,
  Age INT
);

-- Import note:
-- If your import wizard cannot parse dates, import Dt_Customer as VARCHAR(20)
-- into a staging table, then convert using STR_TO_DATE(Dt_Customer,'%d-%m-%Y').
-- For a staging table with date text, use:
-- UPDATE marketing_campaign_staging
-- SET Dt_Customer = STR_TO_DATE(Dt_Customer, '%d-%m-%Y');

-- Validate loaded row count and quality.
SELECT COUNT(*) AS customer_records FROM marketing_campaign_raw;
SELECT COUNT(*) AS missing_income_rows FROM marketing_campaign_raw WHERE Income IS NULL;
SELECT Response, COUNT(*) AS customer_count
FROM marketing_campaign_raw GROUP BY Response ORDER BY Response;

-- Create an analysis view with derived fields.
CREATE OR REPLACE VIEW marketing_campaign_analysis AS
SELECT
  m.*,
  YEAR(CURDATE()) - m.Year_Birth AS Age_Calculated,
  COALESCE(m.MntWines,0) + COALESCE(m.MntFruits,0) +
    COALESCE(m.MntMeatProducts,0) + COALESCE(m.MntFishProducts,0) +
    COALESCE(m.MntSweetProducts,0) + COALESCE(m.MntGoldProds,0) AS Total_Spend,
  COALESCE(m.NumWebPurchases,0) + COALESCE(m.NumCatalogPurchases,0) +
    COALESCE(m.NumStorePurchases,0) AS Total_Purchases,
  COALESCE(m.AcceptedCmp1,0) + COALESCE(m.AcceptedCmp2,0) +
    COALESCE(m.AcceptedCmp3,0) + COALESCE(m.AcceptedCmp4,0) +
    COALESCE(m.AcceptedCmp5,0) AS Total_Campaigns_Accepted
FROM marketing_campaign_raw m;

-- 1. Total number of customer records / encounters.
SELECT COUNT(*) AS total_customer_records FROM marketing_campaign_analysis;

-- 2. Top product categories by total spend (dataset records category spend, not item units).
SELECT product_category, total_spend
FROM (
  SELECT 'Wines' AS product_category, SUM(MntWines) AS total_spend FROM marketing_campaign_raw
  UNION ALL SELECT 'Meat', SUM(MntMeatProducts) FROM marketing_campaign_raw
  UNION ALL SELECT 'Gold', SUM(MntGoldProds) FROM marketing_campaign_raw
  UNION ALL SELECT 'Fish', SUM(MntFishProducts) FROM marketing_campaign_raw
  UNION ALL SELECT 'Sweets', SUM(MntSweetProducts) FROM marketing_campaign_raw
  UNION ALL SELECT 'Fruits', SUM(MntFruits) FROM marketing_campaign_raw
) p
ORDER BY total_spend DESC
LIMIT 10;

-- 3. Count of response values and response rate.
SELECT Response, COUNT(*) AS customers,
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM marketing_campaign_raw), 2) AS pct_customers
FROM marketing_campaign_raw GROUP BY Response ORDER BY Response;

-- 4. Distribution by education and marital status.
SELECT Education, Marital_Status, COUNT(*) AS customers
FROM marketing_campaign_raw
GROUP BY Education, Marital_Status
ORDER BY Education, Marital_Status;

-- 5. Average income of customers (NULLs excluded by AVG).
-- AVG ignores NULL values; use the following query:
SELECT ROUND(AVG(Income),2) AS average_income,
       COUNT(Income) AS valid_income_records,
       SUM(Income IS NULL) AS missing_income_records
FROM marketing_campaign_raw;

-- 6. Accepted promotions by prior campaign.
SELECT 'AcceptedCmp1' AS campaign, SUM(AcceptedCmp1) AS accepted_customers FROM marketing_campaign_raw
UNION ALL SELECT 'AcceptedCmp2', SUM(AcceptedCmp2) FROM marketing_campaign_raw
UNION ALL SELECT 'AcceptedCmp3', SUM(AcceptedCmp3) FROM marketing_campaign_raw
UNION ALL SELECT 'AcceptedCmp4', SUM(AcceptedCmp4) FROM marketing_campaign_raw
UNION ALL SELECT 'AcceptedCmp5', SUM(AcceptedCmp5) FROM marketing_campaign_raw;

-- 7. Distribution of response to the last campaign by demographic group.
SELECT Education, COUNT(*) AS customers, SUM(Response) AS responses,
       ROUND(100.0 * AVG(Response),2) AS response_rate_pct
FROM marketing_campaign_raw GROUP BY Education ORDER BY response_rate_pct DESC;
SELECT Marital_Status, COUNT(*) AS customers, SUM(Response) AS responses,
       ROUND(100.0 * AVG(Response),2) AS response_rate_pct
FROM marketing_campaign_raw GROUP BY Marital_Status ORDER BY response_rate_pct DESC;

-- 8. Average number of children and teenagers in household.
SELECT ROUND(AVG(Kidhome),2) AS avg_children,
       ROUND(AVG(Teenhome),2) AS avg_teenagers
FROM marketing_campaign_raw;

-- 9. Age distribution and outlier review.
SELECT Age_Calculated, COUNT(*) AS customers
FROM marketing_campaign_analysis GROUP BY Age_Calculated ORDER BY Age_Calculated;
SELECT MIN(Age_Calculated) AS min_age, MAX(Age_Calculated) AS max_age, AVG(Age_Calculated) AS average_age
FROM marketing_campaign_analysis;
-- Review unusually high ages (do not delete without business approval).
SELECT ID, Year_Birth, Age_Calculated FROM marketing_campaign_analysis
WHERE Age_Calculated < 18 OR Age_Calculated > 100 ORDER BY Age_Calculated DESC;

-- 10. Average monthly web visits by age group.
SELECT CASE
  WHEN Age_Calculated <= 30 THEN '<=30'
  WHEN Age_Calculated <= 40 THEN '31-40'
  WHEN Age_Calculated <= 50 THEN '41-50'
  WHEN Age_Calculated <= 60 THEN '51-60'
  WHEN Age_Calculated <= 70 THEN '61-70'
  WHEN Age_Calculated <= 80 THEN '71-80'
  ELSE '81+'
END AS age_group,
COUNT(*) AS customers,
ROUND(AVG(NumWebVisitsMonth),2) AS avg_web_visits_month,
ROUND(AVG(NumWebPurchases),2) AS avg_web_purchases
FROM marketing_campaign_analysis
GROUP BY age_group
ORDER BY MIN(Age_Calculated);

-- 11. Enrollments by year of customer registration.
SELECT YEAR(Dt_Customer) AS registration_year, COUNT(*) AS enrollments
FROM marketing_campaign_raw
GROUP BY YEAR(Dt_Customer) ORDER BY registration_year;

-- 12. Average income and web purchases by marital status.
SELECT Marital_Status, COUNT(Income) AS valid_income_records,
       ROUND(AVG(Income),2) AS avg_income,
       ROUND(AVG(NumWebPurchases),2) AS avg_web_purchases
FROM marketing_campaign_raw
GROUP BY Marital_Status ORDER BY avg_income DESC;

-- 13. Income and wine spending relationship (exclude zero/null income).
SELECT Education, COUNT(*) AS customers,
       ROUND(AVG(Income),2) AS avg_income,
       ROUND(AVG(MntWines),2) AS avg_wine_spend,
       ROUND(AVG(MntWines / NULLIF(Income,0)),6) AS avg_normalized_wine_spend
FROM marketing_campaign_raw
WHERE Income IS NOT NULL AND Income > 0
GROUP BY Education ORDER BY avg_wine_spend DESC;

-- 14. Total spending and purchase channel profile.
SELECT Education,
       ROUND(AVG(MntWines + MntFruits + MntMeatProducts + MntFishProducts + MntSweetProducts + MntGoldProds),2) AS avg_total_spend,
       ROUND(AVG(NumWebPurchases),2) AS avg_web_purchases,
       ROUND(AVG(NumCatalogPurchases),2) AS avg_catalog_purchases,
       ROUND(AVG(NumStorePurchases),2) AS avg_store_purchases
FROM marketing_campaign_raw
GROUP BY Education ORDER BY avg_total_spend DESC;
