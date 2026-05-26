# Do film critics and audiences systematically disagree in their ratings and how is this gap different across genres?

## Authors
- Ishan Aiyer
- Walker Simpson
- Oscar Barron
- Walker Simpson

## Project Summary
We collected data on 809 popular films released between 2000 and 2024 and compared ratings across TMDB, IMDB, Rotten Tomatoes, and Metacritic. Through our data analysis, we found that critics have consistently rated films lower than audiences across the 25 years, but the gap between these ratings is slowly diminishing. Over the 25 years, the gap has been most prominent in entertainment-driven genres such as Action and Crime, while Rotten Tomatoes, is more lenient towads Animation and Music movie ratings than Metacritic or audiences. 

## Repository Structure
```output
/
├── notebooks/
   ├── NB01_Data-Collection.ipynb
   ├── NB02_Data-Transformation.ipynb
   ├── NB02b_Database.ipynb
   └── NB03_Data-Analysis.ipynb
├── data/
   ├── raw/
        ├── omdb/
        ├── tmdb/ 
   ├── processed/
        ├── movies_merged.csv
        ├── movies.db
├── docs/                       # Website narratives
└── reflections/                # Individual reflections
└── .env/
└── README.md/     
```                  

## How to Run
1. Reigster for a TMDB API key at https://www.themoviedb.org/settings/api and an OMDB API key at https://www.omdbapi.com/apikey.aspx. 

2. Clone this repository
```bash git 
        git clone https://github.com/lse-ds105/group-project-no-nan-left-behind.git 
```

3. Create a .env file in the directory and add your API keys
    TMDB_API_KEY =  [your_tmdb_key]
    OMDB_API_KEY = [your_omdb_key]

Both these keys are loaded in NB01 using load_dotenv and os.getenv. 

4. Run the notebooks in order:
- **NB01** collects raw data from the TMDB and OMDb APIs and saves JSON responses to `data/raw/`. Note that OMDb's free tier is limited to 1000 requests per day, so data collection is capped at 1000 films. 
- **NB02** cleans and transforms the raw JSON into a merged CSV saved to `data/processed/movies_merged.csv` 
- **NB02b** creates a SQLite database from the cleaned CSV with three tables: `movies`, `ratings`, and `movie_genres` 
- **NB03** reads from the database and produces the analysis and visualisations

## Website
Our findings are presented in our website as well: https://lse-ds105.github.io/group-project-no-nan-left-behind/
