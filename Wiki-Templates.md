## 📋 Wiki Templates

Wiki Templates allow you to predefine reusable content for new wiki pages. Templates are stored as regular wiki pages and benefit from the standard wiki editing experience as well as the approval workflow of this plugin.

### Enabling Templates

Templates can be enabled globally in the plugin settings and individually per project. In the project settings, each template type can be toggled on or off independently. If no type is selected, the template feature is disabled.

| Type       | Description                                              |
| ---------- | -------------------------------------------------------- |
| `global`   | Templates available to all users regardless of role     |
| `projects` | Templates scoped to a specific project                   |
| `roles`    | Templates matched to the current user's role            |

### Template Page Structure

Any wiki page stored under the following structure is automatically recognized as a template. The structure can live in the **same project** or in a **dedicated central project** — or spread across multiple projects.

```
Templates
├── Global
│   └── MyGlobalTemplate
├── Projects
│   └── <project-identifier>
│       ├── MyProjectTemplate
│       └── Roles*
│           └── <role-name>*
│               └── MyProjectRoleTemplate
└── Roles
    └── <role-name>
        └── MyRoleTemplate
```

> `*` Prefix match — e.g. `Roles-1`, `Manager-external` are valid page titles

> **Note:** The root page must be titled `Templates`. All projects with the `Wiki Approval` module enabled are scanned for this structure.

### Template Resolution & Priority

When a user creates a new wiki page, matching templates are collected based on their project and role context:

1. **Global** templates are always included if enabled
2. **Project-specific** templates are included if the current project matches
3. **Role-specific within a project** — if defined, these take priority over global role templates
4. **Global role templates** — only used if no project-level role templates are found for the user

### Permissions

To create or modify template pages, users require the **Edit wiki templates** permission. Without it, saving a page inside the template structure will result in a validation error.

### Creating a New Page from a Template

When creating a new wiki page, a dropdown appears listing all available templates matching the current project and user role. Selecting a template prefills the page content with the template's latest approved version as a starting point — which can then be freely edited before saving.

### Screenshots

<img height="570" alt="Template Page Structure" src="https://github.com/user-attachments/assets/d4e9f4e4-d732-40d6-b69a-50352e6664ec" />

<img height="559" alt="New Wiki Page" src="https://github.com/user-attachments/assets/f013e0ce-dc51-4266-9820-40b8131c7757" />

