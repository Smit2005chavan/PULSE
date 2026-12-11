# PULSE — Engineering Review Notes

This file records review observations for follow-up. It does **not** claim that the issues below have been fixed.

## Findings from the repository review

| Area | Observation | Recommended follow-up |
|---|---|---|
| Python compatibility | The current dependency/runtime combination needs an explicitly tested Python-version range; the setup guide does not define one consistently. | Test a clean install on the intended Python versions and document the supported range. |
| Dynamic HTML | Dynamic values rendered through HTML need context-appropriate escaping. | Audit every dynamic HTML insertion and use safe text rendering or correct HTML escaping. |
| Telegram configuration | The setup guide uses environment variables. A local `.env` file is not automatically loaded unless a dotenv loader is added and invoked. | Either keep the documented environment-variable workflow or add and test explicit dotenv loading. |
| Pattern engines | Both `patterns.py` and `patterns2.py` are present. | Compare their responsibilities and consolidate only after regression tests exist. |
| Forecast engines | Both `forecast.py` and `forecast2.py` are present. | Identify the active implementation and remove duplication only after verifying dashboard and alert call sites. |
| Automated tests | No test suite was visible in the repository root during this review. | Add unit tests for parsing, indicators, forecasts, and risk calculations. |
| Continuous integration | No CI workflow was visible in the repository root during this review. | Add a lightweight workflow for dependency installation, linting, and tests once the test suite exists. |
| Dependencies | The application uses NumPy directly, but `numpy` was not listed explicitly in `requirements.txt`. | Declare direct imports explicitly and keep the dependency file aligned with the tested environment. |

## Scope and status

- This review is a documentation record, not a code remediation.
- No application logic, trading calculations, model behaviour, or runtime configuration has been changed by adding this file.
- Findings should be rechecked against the latest code before implementation.
- PULSE is an informational research tool, not investment advice or an order-execution system.
