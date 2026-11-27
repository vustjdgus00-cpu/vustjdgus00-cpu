# Repository structure guide

Choose a layout based on the work. Keep the repository small and explain directories that are actually used.

## Statistical or financial research

~~~text
project/
├── README.md
├── data/
│   ├── README.md
│   └── raw/                 # ignored; fetch separately when permitted
├── notebooks/               # exploration and research narrative
├── src/                     # reusable analysis code
├── tests/                   # checks for reusable code
├── figures/                 # approved, reproducible figures
├── results/                 # compact tables and metrics, no sensitive rows
├── docs/
├── requirements.txt
└── .gitignore
~~~

## Web application or dashboard

~~~text
project/
├── README.md
├── app.py                   # or framework entry point
├── src/
├── public/                  # only approved static assets
├── tests/
├── docs/
├── requirements.txt         # or package manifest
└── .gitignore
~~~

## Machine-learning project

~~~text
project/
├── README.md
├── data/                    # usually instructions only; exclude raw/private data
├── notebooks/
├── src/
├── tests/
├── configs/                 # no credentials
├── artifacts/               # include only licensed, approved model files
├── results/
├── requirements.txt
└── .gitignore
~~~

## Rules
- Do not commit empty directories just to match a diagram; Git does not track them.
- Put raw data in README instructions or a documented fetch script when redistribution is not allowed.
- Record environment and data versions. Do not share .venv, notebook outputs containing private data, API keys, or company records.
- Use notebooks for exploration and explanation; move repeatable logic into src as it stabilizes.
