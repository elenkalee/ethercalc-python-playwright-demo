# EtherCalc Playwright Demo

![CI](https://github.com/elenkalee/ethercalc-playwright-demo/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Pytest](https://img.shields.io/badge/Pytest-Testing-green)
![Playwright](https://img.shields.io/badge/Playwright-E2E-red)
![Ruff](https://img.shields.io/badge/Ruff-Linting-orange)

Demo automation project created for learning and portfolio purposes.

# EtherCalc Playwright Demo

Demo automation project created for learning and portfolio purposes.

The goal of this project is to practice building a complete test automation framework from scratch using modern QA tools
and approaches.

## Tech Stack

- Python
- Pytest
- Playwright
- Requests
- Allure Report
- GitHub Actions
- Kafka (planned)

## Test Application

The application under test is EtherCalc — an open-source web spreadsheet application.

Official website:
https://ethercalc.net


## Development Setup

Install dependencies:

```bash
pip install -r requirements.txt
```

Install Playwright browsers:

```bash
playwright install chromium
```

Install pre-commit hooks:

```bash
pre-commit install
```