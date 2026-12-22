# Tasks

<!-- Each task: exact file, class/function, design.md section, and its test.
     Delete groups the design doesn't need. -->

## 1. Domain

- [ ] 1.1 `src/<python_module>/domain/<aggregate>/entities.py` - implement `[EntityName]` (design.md § Entities); verify with `tests/domain/<aggregate>/test_entities.py`

## 2. Application

- [ ] 2.1 `src/<python_module>/application/<aggregate>/commands.py` - implement `[CommandName]` (design.md § Commands); verify with `tests/application/<aggregate>/test_commands.py`

## 3. Infrastructure

- [ ] 3.1 `src/<python_module>/infrastructure/repositories/<aggregate>_repository.py` - implement `[AggregateName]RepositoryImpl` (design.md § Repository Implementations); verify with an integration test

## 4. API

- [ ] 4.1 `src/<python_module>/api/<aggregate>_router.py` - implement `[endpoint]` (design.md § API Layer); verify with `tests/api/test_<aggregate>_router.py`

## 5. Frontend

- [ ] 5.1 `frontend/src/<path>/[Component].tsx` - implement `[Component]` (design.md § Frontend Design); verify with a Playwright test where applicable
- [ ] 5.2 Run `/review <change-name>` and resolve blocking findings
