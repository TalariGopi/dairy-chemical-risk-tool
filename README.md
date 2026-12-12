# Dairy Chemical Risk Ranking Tool

Interactive companion to the article "Probabilistic risk ranking of chemical contaminants in dairy products" (Talari, Nag, O'Brien, McNamara and Cummins).

The tool shows the long-term exposure assessment and risk ranking of six chemical contaminants (aflatoxin M1, ochratoxin A, lead, cadmium, nitrate and nitrite) in milk, cheese, butter and cream for Irish adults, teenagers and children, with aflatoxins B1, B2, G1 and G2 as a scenario. It also includes a calculator that runs the exposure model in the browser.

## Contents

- `index.html`: the complete tool. It is a single file and needs no server-side code or external libraries.
- `data/risk_results.csv`: exposure, MOE or coverage ratio, 95% uncertainty intervals and ranking for every contaminant and population group.
- `data/sensitivity_spearman.csv`: Spearman rank correlations between the model inputs and the outputs.
- `data/occurrence_support.csv`: records, detections, results at the reporting limit and lower- and upper-bound mean concentrations by contaminant and matrix (WHO GEMS/Food, European Region).
- `data/scenarios.csv`: fifth-percentile metrics and ranks under each scenario.
- `data/rank_probabilities.csv`: probability of each rank and priority class over the uncertainty iterations.
- `data/data_quality.csv`: data-quality score of the occurrence data for each contaminant.
- `netlify.toml`: Netlify settings.

## Model

Exposure follows Chhaya et al. (2023, 2024), as a long-term mean:

1. P ~ Beta(s + 1, n − s + 1)
2. C̄ = P × C_pos + (1 − P) × C_ND (C_ND = 0 in the lower bound, the LOD or LOQ in the upper bound)
3. EDI = Σ_m (C̄ × IR) / BW
4. MOE = RP / EDI
5. Coverage ratio = HBGV / EDI

## Deploying

1. Create a GitHub repository and upload the contents of this folder.
2. In Netlify, choose "Add new site", then "Import an existing project", and select the repository. Leave the build command empty. The publish directory is the repository root.
3. Netlify gives the site an address ending in `.netlify.app`. You can rename it under Site configuration, then Site details, then Change site name.

## Authors

Gopaiah Talari (developer), Rajat Nag, John O'Brien, Cronan McNamara and Enda Cummins.
UCD School of Biosystems and Food Engineering, University College Dublin, and Creme Global, Dublin.
Funded by the European Union's Horizon 2020 programme under Marie Skłodowska-Curie grant agreement No. 813329 (PROTECT ITN).

## Licence

CC BY-NC 4.0 (see `LICENSE`). Non-commercial use only; commercial use requires written permission from the authors.
Please cite the journal article when using the tool or its data. Contact: gopi.talari@ucd.ie
