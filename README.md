<a className="gh-badge" href="https://datahub.io/core/gini-index"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

The US is the most unequal country in the G7, with a Gini index of 42 against about 32 in France and Britain; Colombia, Brazil and southern Africa are more unequal still. World Bank Gini estimates for about 170 countries, for the years each has a survey between 1963 and 2025, where 0 means everyone has the same income and 100 means one person has it all.

## Data

The data that is contained in the `gini-index.csv` file, under `/data` was
retrieved from [the World Bank](http://data.worldbank.org/indicator/SI.POV.GINI).

The files `gini-index-2014.csv` and `gini-index-2015.csv` hold the same values for those two years only, one row per country.

The World Bank publishes this data under CC BY 4.0. Some countries measure income and others consumption, which usually gives a lower figure, so compare across countries with care.

Most countries have only some years: half have nine or fewer, and only the United States goes back to 1963. The latest year also differs, for example 2024 for the US, 2023 for France and 2021 for Britain.

## Preparation

Run the requirements through `pip` in order to install all required packages to run the script.

`pip install -r scripts/requirements.txt`

The process is recorded and automated in a Python script:

`scripts/process.py`

Or, alternatively just by running:

`make`

## Automation

Up-to-date (auto-updates each 2 month) gini-index dataset could be found on the datahub.io:
https://datahub.io/core/gini-index

## Licence

All data is licensed under the Open Data Commons Public Domain Dedication and License. All code is licensed under the MIT/BSD license.

The World Bank publishes its estimates under CC BY 4.0, which asks you to credit it. A link back or credit to Rufus Pollock and the Open Knowledge Foundation is also much appreciated.
