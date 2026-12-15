# Analysis of Nonprofit Security Grant Data — 12/2026
Advanced Data Assignment 2
This repository contains data, analytic code, and findings that support portions of the article, “[A Federal Grant Program Provides Hundreds of Millions of Dollars to Vulnerable Nonprofits. Most of the Recipient Organizations are Jewish.](https://docs.google.com/document/d/12lr8cr_6JuS9CmjtWb0CfuhQ6IcnnJlnqzuvMaglnKk/edit?usp=sharing),” published December 15, 2026. Please read that article, which contains important context and details, before proceeding.

## Data

This analysis uses one csv of all FY2025 recipients of nonprofit security grants from 11 states.  

The spreadsheet comes from the following sources:

- Name of source:
  - `NPSG-Data.csv`: Raw data of all the recipients, pulled from Google searches.

Each of the spreadsheets contain, among others, the following columns relevant to the analysis:

- `State` — The state the recipient organization is located in. 
- `Recipient` — The name of the recipient organization.
- `Amount` — The amount of funding the organization received.
- `Classification` — Whether the organization represents a particular faith or ethnic identity. 

## Methodology

The notebook [`npsg.ipynb`](notebooks/npsg.ipynb) performs the following analyses:

##### Part 1: Label the organizations

- First, I created lists of words that correspond to different classifications (e.g., Jewish, Muslim, Christian).
- Then, I combed through each recipient organization and checked whether its title contained a word that corresponds to a specific classification, and classified it accordingly. 

##### Part 2: Analysis
- Then I checked how many organizations of each type received funding. More Christian orgs received funding than any other type of organization, followed by Jewish orgs. 
- Then I cleaned the data in the "amount" category so that I could analyze it better, removing commas and dollar signs. I used group by to see funding totals for each type of organization. I also summed all of the data in the "amount" column to see how much funding in total orgs in the 11 states I analyzed received.
- I created an additional column that analyzes how much of the funding total each category of organization received. 


## Outputs

The notebooks output this spreadsheet which contains data on funding toals, so that I could create a visualization in DataWrapper: [`NSPG-grouped.csv`](NSPG-grouped.csv).

## Running the analysis yourself

You can run the analysis yourself. To do so, you'll need the following installed on your computer:

- Python 3
- The Python libraries specified in [`requirements.txt`](requirements.txt)

## Licensing

All code in this repository is available under the [MIT License](https://opensource.org/licenses/MIT). The data file in the output/ directory is available under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0) license. All files in the data/ directory are released into the public domain.

## Feedback / Questions?

Contact Sohini Desai at sohini.desai74@journalism.cuny.edu.
