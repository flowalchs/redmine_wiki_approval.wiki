## Wiki List

The Wiki List provides a filterable, sortable overview of wiki pages across all projects in which you have the **View wiki pages** permission — no matter if the `Wiki Approval` module is enabled in the project. It is based on the standard Redmine query system — known from the issue list — and shows each page together with its approval workflow state.

### Accessing the List

The list is available globally and per project:

| Location               | Description                                                     |
| ---------------------- | --------------------------------------------------------------- |
| `Top menu`             | Global list across all permitted projects                       |
| `Application menu`     | Global list, shown in the menu on project-independent pages     |
| `Project wiki sidebar` | Link **Wiki list** in the wiki sidebar, scoped to the project   |

Each entry point can be toggled in the plugin settings under **Show wiki list in**. Menu entries are shown to users with the **View wiki pages** permission in at least one project. The link in the wiki sidebar is shown in every project.

In a project, the list includes the pages of the project and its subprojects.

### Filters

| Filter            | Description                                                         |
| ----------------- | ------------------------------------------------------------------- |
| `Project`         | Project of the page (global list only)                              |
| `Subproject`      | Subprojects of the current project (project list only)              |
| `Title`           | Title of the wiki page                                              |
| `Parent page`     | Title of the parent page                                            |
| `Author`          | Author of the first version of the page                             |
| `Updated by`      | Author of the latest version of the page                            |
| `Created`         | Creation date of the page                                           |
| `Updated`         | Date of the latest version                                          |
| `Locked`          | Whether the page is locked (protected)                              |
| `Watcher`         | Users watching the page                                             |
| `Workflow status` | Status of the current approval workflow                             |
| `Workflow starter`| User who started the approval workflow                              |
| `Step status`     | Status of an individual approval step                               |
| `Step user`       | Assigned approver of a step — includes groups the user is member of |

> User filters support `<< me >>` for the currently logged-in user.

### Columns

| Column              | Description                                                |
| ------------------- | ---------------------------------------------------------- |
| `Project`           | Project of the page                                        |
| `Title`             | Title of the wiki page                                     |
| `Parent page`       | Title of the parent page                                   |
| `Version`           | Current version of the page                                |
| `Revision`          | Latest approved version                                    |
| `Updated`           | Date of the latest version                                 |
| `Comment`           | Comment of the latest version                              |
| `Updated by`        | Author of the latest version                               |
| `Author`            | Author of the first version                                |
| `Created`           | Creation date of the page                                  |
| `Locked`            | Whether the page is locked                                 |
| `Watchers`          | Users watching the page                                    |
| `Status`            | Status of the current approval workflow                    |
| `Workflow starter`  | User who started the approval workflow                     |
| `Approval workflow` | Assigned approvers and their step status                   |
| `Workflow updated`  | Last change of the approval workflow                       |

All columns except `Approval workflow` and `Watchers` are sortable.

### Grouping

Results can be grouped by `Project`, `Parent page`, `Status`, `Locked`, `Updated by` and `Author`. Each group shows the number of matching pages.

### Saved Queries

Queries can be saved like issue queries — private or public, global or for a single project. Saved queries are listed in the sidebar of the wiki list.

### Defaults

In the plugin settings under **Wiki approval list defaults**:

- **Default columns** — columns shown when no query is selected
- **Default query** — a public, global query that is applied automatically when opening the list. If the query is not visible to the user, the default columns are used instead.

Default columns:

```
Project, Title, Parent page, Version, Revision, Updated, Status, Workflow starter, Approval workflow
```

### Permissions

Only pages of projects in which the user has the **View wiki pages** permission are listed — the `Wiki Approval` module does not have to be enabled. Pages of projects without the module have no approval workflow, the workflow columns stay empty. Filter values for users and groups are limited to members of these projects.

### REST API

The list is also available via the REST API and supports the same filters, sorting and paging parameters as the issue API (`offset`, `limit`, `query_id`, `sort`, filter parameters).
[API docs](https://flowalchs.github.io/redmine_wiki_approval/)

```
GET /wiki_approval.json
GET /projects/<project-identifier>/wiki_approval.json
```

Example:

```
GET /wiki_approval.json?set_filter=1&f[]=status&op[status]==&v[status][]=pending&limit=25
```

### Screenshots

<img alt="image" src="https://github.com/user-attachments/assets/2c1ddf06-c125-437c-96cd-c1126eccc630" />
