# CBS Pompprijzen MVP

Data engineering case voor IG&H. Een MVP die historische pompprijzen 
ophaalt van het CBS, opslaat in DuckDB, verrijkt en visualiseert.

## Architectuur
CBS API -> Python -> DuckDB  -> SQL  -> Plotly 

## Hoe te draaien

1. Installeer dependencies:
pip install -r requirements.txt

2. Open `Main.ipynb` in VS Code of Jupyter

3. Run alle cellen van boven naar beneden (Run All)

## Bestandsoverzicht

- `Main.ipynb`: Jupyter notebook met de volledige pipeline en analyses
- `cbs_pompprijzen.duckdb`: DuckDB database (wordt automatisch aangemaakt)
- `requirements.txt`: Python dependencies

## Tijd besteed

- 4/5 uur, conform case-richtlijn.

## Auteur

Ibrahim Errahoui 25-27 april 2026