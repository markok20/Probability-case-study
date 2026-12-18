# Probability-case-study
Probability case study on NHL and Kiekko-Espoo games

# Do ice hockey teams win more often at home when fans are in the arena?

Probability course final project (Stanford "Probability for Artificial Intelligence" / Code in Place).

## Question

Is the home-team win probability different when arenas are empty? 

Natural experiment: the 2020-21 NHL season, when many arenas had no fans. 

A small case study of Kiekko-Espoo (home vs. away, 2026) is included.

## Files

- `nhl_analysis.ipynb` - NHL analysis (download, attendance labels, Beta-Binomial model, plots, robustness checks)
  
- `espoo_analysis.ipynb` - Kiekko-Espoo home vs. away case study
- 
- `kiekkoespoo_2026.xlsx` - 33 regular-season games, 1.9.-14.12.2026, copied from https://kiekko-espoo.fi/ottelut-ja-liput/
  
- `writeup.pdf` - 2-page report

## Data

- NHL regular-season results 2018-19 to 2022-23 from Hockey-Reference (hockey-reference.com/leagues/NHL_YEAR_games.html), downloaded once in December 2026. Not redistributed here; the notebook downloads it again.
- 
- Kiekko-Espoo results: see above.

## Model

Each game is a Bernoulli trial (home team wins with probability p). Flat Beta(1,1) prior; posterior Beta(1+w, 1+n-w) for each group (full / limited / no fans). 

Groups are compared by sampling the posteriors.

## Main result

Home win rate 53.5% with fans (n=4,813) vs. 51.8% without fans (n=558); difference about +1.7 points, 95% interval -2.7 to +6.1, P(fans better) about 0.78. Suggestive, not conclusive.

## Limitations

"No fans" is inferred from blank attendance in 2020-21; the test set was not fully blind; team strength was not controlled for; Kiekko-Espoo has only 33 games.

## AI use

Claude (Anthropic) was used for drafting and checking the code. See `writeup.pdf`.
