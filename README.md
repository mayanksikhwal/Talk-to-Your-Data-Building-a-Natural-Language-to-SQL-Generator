# Talk-to-Your-Data-Building-a-Natural-Language-to-SQL-Generator

## Project Description
This project demonstrates the creation of a Text-to-SQL system using prompt engineering with the Google Gemini API. The system translates natural language questions into SQLite queries based on a predefined database schema. The project involves setting up a database, loading sample e-commerce data, and using a language model to generate SQL queries from user input. It also includes a tangent on generating dummy data with Mockaroo and an assignment to create and integrate an employee dataset.

## Tech Stack
* **Python:** The primary programming language used for the analysis and model building.
* **pandas:** Used for data loading, manipulation, and analysis.
* **sqlite3:** Used for interacting with the SQLite database.
* **Google GenAI:** Used for interacting with the Google Gemini API for Text-to-SQL translation.
* **Google Colab:** The environment where the notebook was developed and executed.
* **curl:** Used for downloading data from Mockaroo.

## How to Run
1. **Open the notebook in Google Colab:** Upload or open the notebook file (.ipynb) in your Google Colab environment.
2. **Install dependencies:** Ensure you have the necessary libraries installed. If running in a new Colab environment, you can install them using pip (refer to the requirements.txt file generated earlier).
3. **Set up Google API Key:** Obtain a Google API key from Google AI Studio and add it to Colab's Secrets Manager as `GOOGLE_API_KEY`.
4. **Run all cells:** Execute all the code cells in the notebook sequentially from top to bottom. This will download the data, set up the database, load the data, configure the GenAI client, and allow you to test the Text-to-SQL functionality.

## Screenshots

**Generation of Simple employee dataset using pandas**

<img width="569" height="315" alt="image" src="https://github.com/user-attachments/assets/c551444f-bde7-4350-827b-62598d63486b" />
