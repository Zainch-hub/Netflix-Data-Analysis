# Netflix Data Analysis

## Project Overview

This project analyzes the Netflix titles dataset to understand the content available on Netflix and identify useful business insights.

The analysis focuses on content types, ratings, countries, directors, genres, release trends, and content additions over time.

## Business Questions

The project answers 9 business questions, including:

- Which content type is more common on Netflix?
- Which years had the most content added?
- Which content rating is most common?
- Which countries have the most content?
- Which directors have the most titles?
- Which genres are most common?
- How have Movies and TV Shows changed over the years?
- Which month had the most titles added?
- How do content ratings differ between Movies and TV Shows?

## Dataset

The dataset contains Netflix Movies and TV Shows with information such as:

- Title
- Type
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Genre
- Description

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Data Cleaning

The dataset was cleaned before analysis by:

- Checking missing values
- Handling missing directors, cast, and country values
- Removing rows with missing critical values where appropriate
- Checking for duplicate records
- Converting `date_added` into datetime format
- Extracting year and month information
- Splitting and expanding multiple genres for genre analysis

## Key Business Insights

1. Movies are more common than TV Shows on Netflix, with a much larger number of movie titles.

2. The USA has the highest amount of content compared with the other countries in the dataset.

3. 2020 was the year when the most content was added to Netflix.

4. International Movies is the most common genre in the Netflix dataset.

5. TV-MA is the most common content rating on Netflix, followed by TV-14.

6. Netflix has added more Movies than TV Shows over the years, although both types of content increased significantly.

7. January had the highest number of titles added to Netflix compared with the other months.

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install -r requirements.txt
