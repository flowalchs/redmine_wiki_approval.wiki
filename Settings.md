## Settings

### Plugin Settings

The plugin provides global settings that control how the wiki approval workflow behaves. They are found under **Administration → Wiki approval**.
Most options support three modes:

- **Yes** – Enabled globally for all projects
- **No** – Disabled globally
- **Configurable per project** – Can be configured individually per project

If a setting is configured as **Configurable per project**, it can be changed in the [project settings](#project-settings).

Available settings:

- **Wiki comment required**
  Requires users to enter a comment when editing or saving wiki pages.
- **Wiki Content Drafts enabled**
  Enables saving draft content while editing wiki pages, allowing users to store intermediate changes before publishing.
- [**Wiki comments enabled**](https://github.com/flowalchs/redmine_wiki_approval/wiki/Wiki-Comments)
  Enables inline comments on selected text and page comments, with replies and resolve/reopen.
- **Enable per-project sidebar settings**
  Allows each project to define its own sidebar approval status configuration.
  - **Default workflow information in the sidebar for selected statuses**
    Defines for which approval states the workflow information is shown in the sidebar.
    This is a **multi-select field** (not Yes/No/Project).
    The selected statuses are used globally unless project-specific settings are enabled.
- [**Wiki Template Scope**](https://github.com/flowalchs/redmine_wiki_approval/wiki/Wiki-Templates)
  Defines which template types are active. This is a **multi-select field** (global, projects, roles).
  If nothing is selected, the wiki template feature is disabled.
  Can be overridden per project to enable or restrict specific template types independently.
- **Wiki draft/publish enabled**
  Enables draft and publish functionality for wiki pages.
- **Wiki approval enabled**
  Enables the approval workflow for wiki content.
  - **Approval required**
    Requires approval before content can be published.
  - **Approval workflow for next version**
    Once an approval workflow was started for a page, approval is also required for its future versions.

<img alt="Plugin settings" src="images/settings/plugin-settings.png" />

- [**Show wiki list in**](https://github.com/flowalchs/redmine_wiki_approval/wiki/Wiki-List)
  Defines where the wiki list is linked: top menu, application menu and/or project wiki sidebar.
- **Wiki approval list defaults**
  Default columns and a default public query used when opening the wiki list.

<img alt="Plugin settings, wiki list" src="images/settings/plugin-settings-2.png" />

### Project Settings

Configure the approval workflow at project level under **Project → Settings → Wiki approval**.
Global defaults are defined by the administrator. Project-specific settings are only available if they are set to **Configurable per project** in the plugin settings.

<img alt="Project settings" src="images/settings/project-settings.png" />
