# NXERGY — Module Development Guidelines

## 1. Development Workflow

NXERGY uses a modular development workflow with Git branches and Pull Requests.

- `main`: Stable and approved release.
- `development`: Team integration branch.
- `feature/...`: Individual module development branches.

All module contributions must be submitted through a Pull Request targeting `development`.

Only the Solution Lead is responsible for final integration and release to `main`.

## 2. Module Ownership

Each contributor must work within their assigned module folder under `02_Module_Development/`.

The 11 modules are:

1. `01_Energy_Matcher`
2. `02_Solar_Assessment`
3. `03_Solar_Savings`
4. `04_Policy_Intelligence`
5. `05_ROI_Calculator`
6. `06_Financing_Simulator`
7. `07_Zone_Readiness`
8. `08_Energy_Audit`
9. `09_Carbon_ESG`
10. `10_Smart_Monitoring`
11. `11_Action_Plan_Report`

Do not modify another contributor's module without approval.

## 3. Branch Naming

Create a feature branch from `development`.

Use this naming format:

`feature/module-name`

Examples:
- `feature/energy-matcher`
- `feature/solar-assessment`
- `feature/roi-calculator`
- `feature/carbon-esg`

Do not develop directly on `main` or `development`.

## 4. File Structure

Each module should contain, where applicable:

- `README.md` — Module purpose, features and instructions.
- `index.html` — Standalone module interface.
- `style.css` — Module-specific styles.
- `script.js` — Module-specific logic.
- `data/` — Sample or test data.
- `tests/` — Test cases and validation notes.

Keep module files independent and avoid modifying the main demo HTML.

## 5. Language Requirements

NXERGY supports English, Chinese and Bahasa Melayu.

- English interface: English only.
- Chinese interface: Chinese only.
- Bahasa Melayu interface: Bahasa Melayu only.

Technical terms, standard abbreviations, units and official organisation names may remain unchanged where appropriate.

All user-facing text should support the platform's language selection.

Do not mix languages within the same interface view.

## 6. Development Standards

Every module must:

- Have a clear purpose and defined scope.
- Use consistent naming and layout conventions.
- Validate user inputs.
- Display appropriate error and empty states.
- Work on desktop and mobile screens.
- Avoid unsupported claims and misleading results.
- Clearly identify assumptions, estimates and illustrative data.
- Provide source references for policy, financial and technical claims.

Do not present estimated results as official figures or guaranteed outcomes.

## 7. Module Integration

Each module must be developed and tested independently before integration.

Contributors must document:

- Required input data.
- Output data.
- Main functions.
- Dependencies.
- Integration instructions.
- Known limitations.

Do not overwrite or directly modify the V9/V10 main demo.

The Solution Lead will review and integrate approved modules.

## 8. Testing Requirements

Before submitting a Pull Request, verify:

- Main features work correctly.
- Input validation works.
- No obvious browser errors occur.
- Language switching works.
- Layout is readable on desktop and mobile.
- Sample data produces reasonable results.
- Assumptions and limitations are documented.

## 9. Pull Request Requirements

Every Pull Request must include:

1. Module name.
2. Summary of changes.
3. Features completed.
4. Testing performed.
5. Known issues or limitations.
6. Screenshots where applicable.

Pull Requests must target `development`, not `main`.

Wait for review and approval before merging.

## 10. Important Rules

- Do not edit another person's module without permission.
- Do not commit passwords, API keys or private credentials.
- Do not claim a feature is complete if it has not been tested.
- Do not overwrite the stable main demo.
- Keep commits focused and describe changes clearly.

**Final responsibility:** The Solution Lead manages integration, quality assurance and the final release of NXERGY.
