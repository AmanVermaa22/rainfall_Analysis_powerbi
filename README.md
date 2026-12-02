
# Climate for Crops Analytics Dashboard | AWS + Snowflake + Power BI

An end-to-end cloud analytics project that ingests historical climate data with respect to various crops into AWS, transforms and models it in Snowflake, and visualizes climate trends, regional patterns, and seasonal variations through an interactive Power BI dashboard.

# Climate for Crops Analytics Dashboard

### Dashboard Link : [https://app.powerbi.com/groups/me/reports/384d017e-e935-44dc-9e7d-1626c1a36de1/ReportSection](https://app.powerbi.com/links/w9IMYo-WAH?ctid=56c1d497-700b-49cf-8f8d-3dd6b20d522f&pbi_source=linkShare&bookmarkGuid=e08744b0-7e06-40c6-a172-eee2c78ef85e)

## Problem Statement

Built an end-to-end cloud analytics solution to analyze historical climate data. Stored raw data in Amazon S3, performed data loading and SQL-based transformations in Snowflake, and developed an interactive Power BI dashboard to analyze climatic conditions trends by year and region. The project demonstrates skills in cloud data engineering, data warehousing, SQL, data modeling, and BI reporting.


### Steps followed 

- Step 1 : Creating Amazon S3 Bucket & loading data into it
- Step 2 : Creating the Role
- Step 3 : Creating the Integration Object & updating the Trust Policy
- Step 4 : Loading Data into Snowflake
- Step 5 : Understanding data and transforming it using Snowflake.

            create table agriculture as
            select * from pbi_dataset;


            select * from agriculture;


            update agriculture
            set rainfall = 1.1*rainfall;

            update agriculture
            set area = 0.9*area;

            select * from agriculture;


            //Year 2004 & 2009 - Y1
            //Year 2010 & 2015 - Y2
            //Year 2016 & 2019 - Y3

            ALTER TABLE Agriculture
            add Year_Group String;

            select * from agriculture;

            //1st update
            update agriculture
            set year_group = 'Y1'
            where year >=2004 and year<=2009

            //2nd update
            update agriculture
            set year_group = 'Y2'
            where year >=2010 and year<=2015


            //3rd Update
            update agriculture
            set year_group = 'Y3'
            where year >=2016 and year<=2019


            select * from agriculture;
       
- Step 6 : Adding Rainfall Groups column

            //Rainfall_Groups
            //Min 255 Max 4103

            //rainfall 255 & 1200 - Low
            //rainfall 1200 2800 - Medium
            //Rainfall 2800 & 4103 - High

            alter table agriculture
            add rainfall_groups string;

            select * from agriculture;

            //1st Update
            update agriculture
            set rainfall_groups = 'Low'
            where rainfall>=255 and rainfall<1200

            //2nd update
            update agriculture
            set rainfall_groups = 'Medium'
            where rainfall >=1200 and rainfall<2800

            //3rd update
            update agriculture
            set rainfall_groups='High'
            where rainfall >=2800

            select * from agriculture;

- Step 7 : Adding Rainfall Analysis page in the Power Bi
<img width="1857" height="881" alt="Screenshot 2026-12-02 094849" src="https://github.com/user-attachments/assets/29c118c9-b691-4ad4-8903-fca3b9765329" />

- Step 8 : Adding Other Pages to the Power Bi report
<img width="1870" height="857" alt="temp" src="https://github.com/user-attachments/assets/f16aeef0-dc15-4996-ba9c-49188dcc604f" />

<img width="1865" height="805" alt="hum" src="https://github.com/user-attachments/assets/52d9c8b2-6b2d-44a9-bdb3-953d6b79260b" />

<img width="1857" height="807" alt="yield" src="https://github.com/user-attachments/assets/164c4407-6f1a-43bc-91be-fc6625dbc835" />

- Step 9 : Publishing the report to Power Bi Service
<img width="1647" height="755" alt="publish" src="https://github.com/user-attachments/assets/c3c0e8e0-48e6-4ba8-af17-5a9307708ba1" />
