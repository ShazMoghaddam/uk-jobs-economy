# Changelog

All notable changes to this project are listed here. Data refreshes from the ONS aren't listed one by one; each
arrives as its own pull request from the Refresh data workflow.

## Unreleased

- bezel-charts is now pinned to exactly one version instead of a minimum. The checks redraw every chart and
  compare it byte for byte, so a new Bezel Charts release could fail them on unrelated pull requests
- New Redraw charts workflow: on Dependabot's pull requests it redraws the charts, commits them to the same
  pull request and runs the checks again. It stops without committing if anything other than the charts
  changes. It uses the shared workflow from Bezel Charts, so a fix there reaches every project
- Dependabot, which this project didn't have: bezel-charts gets a pull request of its own, checked monthly, and
  the other Python packages and the GitHub Actions are grouped
- The checks can be run by hand from the Actions tab
- The Refresh data workflow now commits the charts' data snapshots (`charts/*.spec.json`) along with the
  charts. It left them out, so each monthly refresh failed the checks on main
- Each chart now has a data snapshot next to it (`charts/<name>.spec.json`, from Bezel Charts 1.13.0): the
  exact data and options it was drawn from. If a future Bezel Charts release changes what a chart says, not
  just how it looks, the Redraw charts workflow stops and asks for a look instead of committing. Bezel Charts
  is now 1.13.0, which draws every chart exactly as before
- Removed the fixed random seed from the chart scripts. Bezel Charts has drawn the same SVG every time since
  1.11.0, so it was no longer needed. The charts are unchanged
- pandas 3.1.1 and the latest openpyxl
- This changelog

## v1.0.0 · November 2026

The launch of **Jobs & the Economy**, a free UK data challenge about work: who has it, who's looking, who's
stepped away, and whether pay is keeping up.

- **State of UK jobs report:** eight findings, each with a chart and a plain-English explanation: headline
  numbers, unemployment since 1971, jobs per unemployed person, long-term sickness, real pay, regions, young
  people and the Phillips curve, plus where the survey and payroll figures disagree
- **Self-updating charts:** `data/fetch.py` pulls the latest ONS figures and `findings/build.py` redraws every
  chart and rewrites the report. A scheduled workflow keeps them current, and CI checks every change
- **"Right now" tiles** for unemployment, employment, inactivity, youth unemployment, vacancies and real pay,
  in two rows of three on the README and in the report
- **December 2026 challenge: Where did the workers go?**, with beginner, intermediate and expert levels, a
  CONTRIBUTING guide and a submission template, and a roadmap for January to April 2027
- Yearly averages are added up exactly (`math.fsum`), so the charts come out the same with any version of
  pandas or NumPy
- Key findings on the README, and credit to [bezel-charts](https://pypi.org/project/bezel-charts/), which draws
  every chart
