# Evaluating Model Performance Under Incomplete Information

An applied model-validation project using NFL play data to examine whether missing contextual information affects every operating situation equally.

## Project question

Additional information usually improves a predictive model. The more useful operational question is whether missing information creates a small, uniform decline or disproportionately weak performance in particular segments.

This project compares:

- A **limited-context model** using quarter, down, yards to go, and field position.
- A **context-rich model** that additionally uses offensive formation, receiver alignment, and pre-snap motion.

Both models predict whether a play is pass-oriented and are evaluated on games excluded entirely from training.

## Key results

The final modeling sample contained 15,936 plays across 136 games. A game-level split assigned 102 games to training and 34 unseen games to testing.

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Majority-class baseline | 63.5% | 0.500 |
| Limited context | 63.8% | 0.686 |
| Context rich | 76.6% | 0.822 |

The context-rich model improved overall accuracy by 12.9 percentage points over the limited model. However, its effect varied across operating situations:

| Yards-to-go segment | Test plays | Error reduction |
|---|---:|---:|
| Short (1-3 yards) | 581 | 17.9 percentage points |
| Medium (4-6 yards) | 556 | 13.5 percentage points |
| Standard (7-10 yards) | 2,493 | 13.7 percentage points |
| Long (11+ yards) | 433 | 0.7 percentage points |

The additional context was most valuable in ambiguous short-yardage situations and contributed little in long-yardage situations, where the basic game state already strongly suggested a pass.

## Business takeaway

> Good overall performance does not mean a model works equally well in every situation.

Aggregate metrics can conceal weak performance under particular operating conditions. Models that may receive incomplete information should therefore be validated and monitored across meaningful segments, not only through one headline accuracy measure.

## Methodology

1. Loaded play-level and player-level data.
2. Aggregated player motion fields into play-level indicators.
3. Removed nullified plays and records missing required fields.
4. Held out complete games using a grouped train-test split.
5. Trained comparable logistic-regression models with limited and enriched information.
6. Evaluated accuracy, ROC-AUC, precision, recall, and confusion matrices.
7. Monitored changes in error across formations, distance situations, and motion status.

Defensive-coverage labels were excluded from the final model because their availability before the snap could not be confirmed. This avoids presenting potentially unavailable information to the model.

## Repository contents

- `nfl_model_validation_final.ipynb` - complete analysis, visualizations, and interpretation
- `requirements.txt` - Python dependencies
- `.gitignore` - prevents local data and generated files from being committed

## Running the notebook

1. Create and activate a Python environment.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Place `plays.csv` and `player_play.csv` in the repository directory.
4. Open `nfl_model_validation_final.ipynb` and run all cells.

## Data availability

The project uses files associated with the 2025 NFL Big Data Bowl. The raw data are intentionally not included in this repository. Anyone reproducing the analysis must obtain authorized access to `plays.csv` and `player_play.csv` separately.

## Limitations

- This is an applied validation case study, not a causal analysis.
- “Systematic error” refers to repeatable performance differences across play situations, not demographic fairness.
- Formation and receiver alignment are both model inputs and analysis categories; the yards-to-go analysis provides a less circular segment comparison.
- Results are based on logistic regression and one grouped train-test split.

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, and Jupyter.
