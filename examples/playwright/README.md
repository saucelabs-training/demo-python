# Playwright Examples

Playwright tests for the [Sauce Demo](https://www.saucedemo.com/) website, written with pytest and
[`pytest-playwright`](https://github.com/microsoft/playwright-python).

The [`saucelabs-playwright`](https://pypi.org/project/saucelabs-playwright/) plugin runs the same
tests on Sauce Labs browsers. The tests need no Sauce Labs code: they only use the native `page`
fixture.

## Prerequisites

- Python 3.12 or later and `pipenv`
- For Sauce Labs runs: `SAUCE_USERNAME` and `SAUCE_ACCESS_KEY` environment variables
- For local runs: Playwright browsers, installed with `pipenv run playwright install`

## Running Tests

Install the dependencies:
```bash
pipenv install
```

Run all tests on Sauce Labs:
```bash
pipenv run playwright-tests
```

Run all tests on a local browser (turns the plugin off):
```bash
SAUCE_PW_SDK_DISABLED=1 pipenv run playwright-tests
```

Native `pytest-playwright` flags work the same way on both, for example:
```bash
pipenv run pytest --browser=firefox --tracing=retain-on-failure .
```

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `SAUCE_USERNAME` / `SAUCE_ACCESS_KEY` | - | Sauce Labs credentials. Required unless the plugin is off |
| `SAUCE_REGION` | `us-west-1` | Sauce Labs data center (`us-west-1`, `us-east-4` or `eu-central-1`) |
| `SAUCE_BUILD_NAME` | generated per run | Build name shown on the Sauce Labs dashboard |
| `SAUCE_PW_SDK_DISABLED` | unset | `1`, `true` or `yes` runs the tests on local browsers |
| `SAUCE_PW_SDK_PLATFORM_NAME` | `Linux` | Sauce Labs platform: `Linux` or `Windows 11` |
| `SAUCE_TUNNEL_NAME` | unset | Sauce Connect tunnel to use |

See the [`saucelabs-playwright` page](https://pypi.org/project/saucelabs-playwright/) for the full
list and for what the plugin sends to Sauce Labs.

`playwright` is pinned to a version Sauce Labs supports. Check that list before you upgrade it.

## Viewing Test Results

Results show up in the [Sauce Labs Dashboard](https://app.saucelabs.com/), grouped under the build
name.
