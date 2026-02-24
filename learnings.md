**Date: 24 feb,2026**
**Chapter 1: Architecture Overview**

1. `Three-Tier Architecture`
Odoo follows a modular, three-tier structure:
`Presentation Tier`: HTML5, JavaScript, and CSS.
*Note: Odoo is transitioning from legacy JS to the OWL (Odoo Web Library) framework.*
`Logic Tier`: Exclusively Python. This layer handles the business rules.
`Data Tier`: PostgreSQL RDBMS.

2. `Modules & Apps`
Everything in Odoo is a module (also called addons).
`Module`: A collection of functions and data targeting a specific purpose.
`App`: A module that is flagged as a main user-facing application (e.g., "Accounting" or "CRM").
`addons_path`: The directory where the Odoo server looks for these modules.

3. `Composition of a Module`
A module can contain:
`Business Objects`: Python classes mapped to the database via the ORM (Object-Relational Mapping).
`Object Views`: XML files defining the User Interface (UI).
`Data Files`: XML or CSV files for configuration, security rules, and demonstration data.
`Web Controllers`: Python code to handle browser requests (routing).
`Static Web Data`: Images, CSS, or JS files.

4. `Standard Module Structure`
A typical module directory looks like this:
your_module/
```
├── models/             # Business objects (Python)
│   ├── *.py
│   └── __init__.py
├── data/               # Configuration/Demo data (XML)
│   └── *.xml
├── views/              # UI Definitions (XML)
│   └── *.xml
├── __init__.py         # Imports Python packages
└── __manifest__.py     # Module metadata (name, version, dependencies)
```

5. Odoo Editions
`Community`: Open-source version.
`Enterprise`: Licensed version. Technical difference: Enterprise is simply a set of extra modules installed on top of the Community modules.


**Chapter 2: A New Application (Real Estate)**
1. `Project Goal: Real Estate Advertisement`
The tutorial focuses on building a Real Estate module from scratch.
Purpose: Manage property listings, types, and offers.
Key Logic: Sellers can accept/refuse offers; buyers can bid above or below price.

2. `Preparing the Addon Directory`
Every Odoo module must reside in a folder within the addons_path.
Module Name: estate
Location: /home/$USER/src/tutorials/estate

3. `The Minimum Skeleton`
A module requires at least two files to be recognized by Odoo:
- __init__.py: Tells Python the directory is a package. Can remain empty for now.
- __manifest__.py: The "ID Card" of the module. It contains metadata and configuration.

The __manifest__.py File
This file is a Python dictionary. Key fields learned:
- `name`: (Required) The display name of the module.
- `depends`: A list of other modules required for this one to work (e.g., ['base']).
- `application`: A boolean (True/False). If True, the module is categorized as an App (main business logic) rather than just a technical module.
- `installable`: (Implied) If the module can be installed.

Example Manifest:
{
    'name': 'Real Estate',
    'depends': ['base'],
    'application': True,
}

4. `How Odoo Handles Dependencies`
Dependencies in Odoo work like Linux package managers (apt, dnf):
If you install estate, Odoo will automatically install all modules in the depends list first.
If a dependency is uninstalled, any module depending on it is also uninstalled.

5. `Getting the Module to Appear`
To see your new module in the Odoo Interface:
Restart the Server: Odoo must scan the directory for new folders.
Enable Developer Mode: Go to Settings -> Activate the developer mode.
Update Apps List:
Go to the Apps menu.
Click Update Apps List (Only visible in Developer Mode).
Search for the module: Remove the default "Apps" filter if application: True was not set, or search for "estate".

6. `Key Takeaways`
Developer Mode is mandatory for administrative tasks like updating the app list.
Setting 'application': True makes the module easier to find in the UI.
Installing an "empty shell" module works, but it won't show any menus or views until they are explicitly defined.

**Pro-Tip**:
- `Issue`: Module not appearing.
- `Solution`: Check if the `addons_path` in the `config file` includes the `parent folder of estate`. Check if `Developer Mode is on`. Ensure __manifest__.py has no syntax errors.

