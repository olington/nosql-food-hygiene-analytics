# UK Food Hygiene and Safety Data Analysis Using MongoDB

## Project Overview

This project investigates food hygiene ratings across food establishments using publicly available data from the UK Food Standards Agency (FSA).

Python, MongoDB, PyMongo and Pandas were used to manage, clean, transform and analyse semi-structured food hygiene records.

The project demonstrates an end-to-end NoSQL data analytics workflow, covering database development, data quality management, exploratory data analysis, location-based filtering and aggregation.

The analysis is designed around the business needs of Eat Safe, Love, a food magazine seeking to identify establishments and geographical areas of interest for future publications.

## Business Problem

Food hygiene ratings provide valuable information about food safety standards, cleanliness and regulatory compliance across food establishments.

However, extracting meaningful information from large collections of semi-structured records can be challenging without an efficient database and analytical solution.

This project addresses the need to organise, query and analyse food hygiene information to identify establishments with strong or poor hygiene scores, investigate geographical differences and support data-driven editorial decisions.

## Project Objectives

- Import and manage semi-structured JSON data using MongoDB.
- Establish a connection between Python and a NoSQL database.
- Perform database updates and data quality improvements.
- Convert inconsistent data types into appropriate numerical formats.
- Analyse food hygiene ratings and inspection scores.
- Perform location-based searches using geographical coordinates.
- Identify establishments with favourable hygiene ratings.
- Compare hygiene performance counts across local authorities.
- Transform MongoDB query results into structured Pandas DataFrames.
- Generate meaningful insights to support business decisions.

## Technologies and Tools

- Python
- MongoDB
- PyMongo
- Pandas
- NoSQL
- JSON
- MongoDB Aggregation Pipeline
- Regular Expressions (Regex)
- PrettyPrint (pprint)
- Jupyter Notebook
- Command Line Interface
- Git and GitHub

## Dataset Overview

The dataset contains historical food hygiene inspection records published by the UK Food Standards Agency.

The records provide information about food establishments, business classifications, geographical locations, local authorities and food hygiene inspection results.

### Data Source

[UK Food Standards Agency — Food Hygiene Rating Open Data](https://ratings.food.gov.uk/open-data/en-GB)

The historical dataset was sourced in September 2022.

### Key Variables

| Variable | Description |
|---|---|
| `BusinessName` | Name of the food establishment |
| `BusinessType` | Classification of the establishment |
| `BusinessTypeID` | Unique business classification identifier |
| `PostCode` | Establishment postcode |
| `LocalAuthorityName` | Local authority responsible for inspections |
| `RatingValue` | Overall food hygiene rating |
| `scores.Hygiene` | Food hygiene inspection score |
| `scores.Structural` | Structural compliance score |
| `scores.ConfidenceInManagement` | Confidence in food safety management |
| `geocode.latitude` | Geographical latitude |
| `geocode.longitude` | Geographical longitude |
| `SchemeType` | Food hygiene inspection scheme |
| `NewRatingPending` | Indicates whether a new rating is pending |

### Understanding the Rating System

Higher numerical `RatingValue` scores indicate more favourable overall food hygiene ratings.

However, the individual inspection scores operate in the opposite direction, where lower scores indicate better performance.

Non-numerical ratings, such as `Pass`, were converted to null values in the numerical rating field to ensure consistency during analysis. These values should not be interpreted as failed inspections.

## Part 1: NoSQL Database Development

### Database Integration

MongoDB was used to store and manage the semi-structured food hygiene records.

The source JSON dataset was imported into MongoDB using the `mongoimport` command-line utility.

### Database Structure

| Database Component | Name |
|---|---|
| Database | `uk_food` |
| Collection | `establishments` |
| Source file | `establishments.json` |
| Database model | Document-oriented NoSQL |

### Database Setup and Validation

The database development process involved:

- Importing JSON records into MongoDB.
- Establishing a MongoDB connection using PyMongo.
- Creating a MongoClient instance.
- Inspecting available databases and collections.
- Verifying the successful import of food establishment records.
- Examining individual documents using `find_one()`.
- Preparing the collection for subsequent analytical queries.

This process demonstrates how Python can be integrated with a document-oriented database to manage and analyse semi-structured information.

## Part 2: Database Management and Data Preparation

### Database Updates

The database was updated to reflect specific business requirements within the project's local analytical dataset.

The data management operations included:

- Inserting a new establishment record for Penang Flavours in Greenwich.
- Identifying the appropriate business classification identifier.
- Updating the newly added establishment with the correct BusinessTypeID.
- Preserving its pending food hygiene rating status.
- Identifying records belonging to the Dover Local Authority.
- Removing Dover records from the project's local analytical collection to meet the specified geographical scope.
- Validating document counts before and after deletion.

These operations demonstrate practical experience with MongoDB CRUD operations: Create, Read, Update and Delete.

### Data Cleaning and Transformation

Initial data exploration identified inconsistencies in the storage formats of numerical variables.

The following transformations were performed:

| Variable | Original Format | Transformed Format |
|---|---|---|
| Latitude | String | Decimal |
| Longitude | String | Decimal |
| RatingValue | String | Integer or null |
| Non-numerical ratings | String | Null in numerical rating field |

MongoDB's `update_many()` functionality was used to apply data transformations across the collection.

These improvements supported accurate numerical comparisons, geographical filtering, aggregation and statistical analysis.

## Part 3: Exploratory Data Analysis

MongoDB queries, aggregation pipelines and Pandas were used to investigate food hygiene performance across establishments and local authorities.

### 1. Establishments with Poor Hygiene Scores

Identified food establishments with a hygiene score equal to 20.

The analysis demonstrates the use of nested document queries and numerical filtering to identify establishments that may require further investigation.

**Reported result:** 41 establishments.

### 2. Highly Rated Establishments in London

Investigated establishments associated with London local authorities that recorded an overall food hygiene rating of four or higher.

Regular expressions were used to identify relevant local authority names, while numerical comparison operators were used to filter food hygiene ratings.

**Reported result:** 34 establishments matching the query conditions.

### 3. Location-Based Food Hygiene Analysis

Performed a geographical search around the location of Penang Flavours in Greenwich.

The analysis involved:

- Extracting the establishment's geographical coordinates.
- Defining a search area within 0.01 degrees of its latitude and longitude.
- Identifying establishments with an overall food hygiene rating of five.
- Ranking the results by hygiene score in ascending order.
- Retrieving the top five establishments within the defined search area.

This demonstrates the use of geographical coordinate filtering, multi-condition queries, sorting and result limiting in MongoDB.

### 4. Local Authority Hygiene Performance Analysis

A MongoDB aggregation pipeline was developed to identify local authorities with the highest number of establishments recording a hygiene score of zero.

The analytical workflow involved:

1. Filtering establishments with a hygiene score of zero.
2. Grouping establishments by local authority.
3. Counting establishments within each group.
4. Sorting the results in descending order.
5. Identifying the ten local authorities with the highest recorded counts.
6. Transforming the results into a Pandas DataFrame.

## Key Findings and Insights

| Analytical Metric | Reported Result |
|---|---:|
| Establishments with a hygiene score of 20 | 41 |
| London-related establishments with ratings of four or higher | 34 |
| Highly rated establishments selected for local comparison | 5 |
| Local authorities selected for hygiene performance comparison | 10 |

The reference aggregation results identified the following five local authorities with the highest counts of establishments recording a hygiene score of zero.

| Local Authority | Establishment Count |
|---|---:|
| Thanet | 1,130 |
| Greenwich | 882 |
| Maidstone | 713 |
| Newham | 711 |
| Swale | 686 |

These findings demonstrate geographical differences in the number of establishments with favourable hygiene scores.

However, establishment counts should be considered alongside the total number of establishments in each local authority before comparing overall hygiene performance.

The results represent historical inspection records and should not be interpreted as current food hygiene ratings.

## MongoDB Techniques Applied

The project demonstrates the practical application of the following NoSQL database operations.

| MongoDB Operation | Application |
|---|---|
| `find()` | Retrieve documents matching analytical conditions |
| `find_one()` | Inspect individual establishment records |
| `insert_one()` | Add a new establishment |
| `update_one()` | Update individual establishment information |
| `update_many()` | Perform collection-wide data transformations |
| `delete_many()` | Remove records outside the analytical scope |
| `count_documents()` | Calculate document counts and validate changes |
| `$regex` | Perform text-based pattern matching |
| `$gte` | Filter numerical rating values |
| `$lte` | Define numerical and geographical boundaries |
| `sort()` | Rank analytical results |
| `limit()` | Restrict the number of returned records |
| `aggregate()` | Execute multi-stage aggregation pipelines |
| `$match` | Filter documents within an aggregation pipeline |
| `$group` | Group records by local authority |
| `$sort` | Rank grouped analytical results |
| `$sum` | Calculate establishment counts |

## Data Engineering and Analytical Workflow

1. Acquire publicly available JSON data.
2. Import records
