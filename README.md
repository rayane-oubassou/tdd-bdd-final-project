# TDD / BDD Final Project: Product Catalog Service

Final project for the IBM **Introduction to Test and Behavior Driven Development** course.

A Flask microservice that manages a product catalog, with:

- **TDD:** unit tests for the `Product` model (`tests/test_models.py`) and the REST API (`tests/test_routes.py`), using fake data from `tests/factories.py`.
- **REST API:** Create, Read, Update, Delete, List all, and List by name / category / availability (`service/routes.py`).
- **BDD:** Behave + Selenium scenarios for the admin UI (`features/products.feature`), with background data loading (`features/steps/load_steps.py`) and step definitions (`features/steps/web_steps.py`).

## Running the tests

```bash
pip install -r requirements.txt
nosetests                      # TDD unit tests
honcho start &                 # start the service
behave                         # BDD scenarios
```
