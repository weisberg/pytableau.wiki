# Testing Plugin

`pytableau` ships a pytest plugin (`pytest-tableau`) with assertion helpers and fixtures for testing Tableau workbooks.

---

## Contents

1. [Installation](#installation)
2. [Assertion helpers](#assertion-helpers)
3. [Fixtures](#fixtures)
4. [Example test file](#example-test-file)
5. [Pytest markers](#pytest-markers)

---

## Installation

```bash
pip install "pytableau[testing]"
```

The plugin registers itself automatically via the `pytest11` entry point — no `conftest.py` changes needed.

---

## Assertion helpers

Import from `pytableau.testing.assertions`:

```python
from pytableau.testing.assertions import (
    assert_field_exists,
    assert_calculation_valid,
    assert_dashboard_contains,
    assert_no_live_connections,
    assert_complexity_grade,
    assert_no_deprecated_functions,
    assert_no_credential_exposure,
    assert_no_custom_sql,
)
```

All helpers raise `AssertionError` with a descriptive message on failure.

---

### assert_field_exists()

```python
assert_field_exists(wb, "Revenue")

# Scoped to a specific datasource
assert_field_exists(wb, "Revenue", datasource="Sales Data")
```

Raises `AssertionError: Field 'Revenue' not found in workbook.`

---

### assert_calculation_valid()

Asserts the field exists AND has a non-empty formula.

```python
assert_calculation_valid(wb, "Margin %")
```

---

### assert_dashboard_contains()

```python
assert_dashboard_contains(
    wb,
    dashboard_name="Executive Summary",
    sheet_names=["Revenue by Region", "Trend Over Time"],
)
```

Raises if the dashboard doesn't exist or any listed sheet is missing from it.

---

### assert_no_live_connections()

```python
assert_no_live_connections(wb)
```

Uses `NoLiveConnectionsRule` internally. Passes if all datasources use Hyper extracts.

---

### assert_complexity_grade()

```python
assert_complexity_grade(wb, max_grade="C")   # default: "C"
assert_complexity_grade(wb, max_grade="B")   # stricter
assert_complexity_grade(wb, max_grade="F")   # always passes
```

Grade scale: `A` (simplest) → `F` (most complex). Asserts the workbook's actual grade is no worse than `max_grade`.

---

### assert_no_deprecated_functions()

```python
assert_no_deprecated_functions(wb)
```

Uses `NoDeprecatedFunctionsRule` internally. Flags any calculated field using a function marked `deprecated=True` in the function registry (e.g. `RAWSQL_REAL`, `RAWSQLAGG_REAL`).

---

### assert_no_credential_exposure()

```python
assert_no_credential_exposure(wb)
```

Uses `CredentialExposureRule` from `pytableau.xml.rules`. Checks connection nodes for plaintext `password` attributes.

---

### assert_no_custom_sql()

```python
assert_no_custom_sql(wb)
```

Uses `CustomSQLAuditRule`. Raises if any datasource contains custom SQL queries.

---

## Fixtures

The plugin registers two pytest fixtures automatically:

### workbook_factory

Returns a callable that opens a workbook by path:

```python
def test_connections_swapped(workbook_factory):
    wb = workbook_factory("tests/fixtures/report.twbx")
    assert wb.datasources["Sales Data"].connections[0].server == "prod-db.corp.com"
```

### workbook (parametrize)

Use with `@pytest.mark.parametrize`:

```python
import pytest

@pytest.mark.parametrize("workbook", ["tests/fixtures/report.twbx"], indirect=True)
def test_no_live_connections(workbook):
    assert_no_live_connections(workbook)
```

---

## Example test file

```python
import pytest
from pytableau.testing.assertions import (
    assert_field_exists,
    assert_calculation_valid,
    assert_dashboard_contains,
    assert_no_live_connections,
    assert_complexity_grade,
    assert_no_deprecated_functions,
    assert_no_custom_sql,
)


@pytest.fixture
def wb(workbook_factory):
    return workbook_factory("tests/fixtures/report.twbx")


class TestFieldContract:
    def test_revenue_field_exists(self, wb):
        assert_field_exists(wb, "Revenue")

    def test_margin_calc_is_valid(self, wb):
        assert_calculation_valid(wb, "Margin %")


class TestDashboardStructure:
    def test_executive_summary_has_required_sheets(self, wb):
        assert_dashboard_contains(
            wb,
            "Executive Summary",
            ["Revenue by Region", "Trend Over Time"],
        )


class TestGovernancePolicy:
    def test_no_live_connections(self, wb):
        assert_no_live_connections(wb)

    def test_acceptable_complexity(self, wb):
        assert_complexity_grade(wb, max_grade="C")

    def test_no_deprecated_functions(self, wb):
        assert_no_deprecated_functions(wb)

    def test_no_custom_sql(self, wb):
        assert_no_custom_sql(wb)
```

---

## Pytest markers

The plugin registers a `tableau_workbook` marker for categorizing workbook tests:

```python
@pytest.mark.tableau_workbook
def test_workbook_health(workbook_factory):
    wb = workbook_factory("report.twbx")
    assert_no_live_connections(wb)
```

Run only workbook tests:

```bash
pytest -m tableau_workbook
```

Exclude workbook tests (fast CI):

```bash
pytest -m "not tableau_workbook"
```
