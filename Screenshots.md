# Screenshots

## Plugin Settings

The plugin provides global settings that control how the wiki approval workflow behaves.  
Most options support three modes:

- **Yes** – Enabled globally for all projects  
- **No** – Disabled globally  
- **Project** – Can be configured individually per project

If a setting is configured as **Project**, it can be overridden in the project settings

Available Settings:

- **Wiki comment required**  
  Requires users to enter a comment when editing or saving wiki pages.
- **Wiki Content Drafts enabled**  
  Enables saving draft content while editing wiki pages, allowing users to store intermediate changes before publishing.
- **Enable per-project sidebar approval settings**  
  Allows each project to define its own sidebar approval status configuration.
  - **Default sidebar approval statuses**  
    Defines which approval states are shown in the sidebar.  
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
    Once enabled, approval will also be required for future versions of the page.
- [**Show wiki list in**](https://github.com/flowalchs/redmine_wiki_approval/wiki/Wiki-List)  
  Defines where the wiki list is linked: top menu, application menu and/or project wiki sidebar.
- **Wiki approval list defaults**  
  Default columns and a default public query used when opening the wiki list.

<img alt="PluginSettings" src="https://github.com/user-attachments/assets/b4d24f80-9fe6-40a0-803b-71084c5198ce" />

<img alt="PluginSettings2" src="https://github.com/user-attachments/assets/dac8ce24-80c7-4a08-b36b-d0970b7db10c" />

---

## Project Settings

Configure the approval workflow at project level.  
Global defaults are defined by the administrator.  
Project-specific settings are only available if they are explicitly enabled at global level.

<img alt="ProjectSettings" src="https://github.com/user-attachments/assets/c56260dd-de3a-4fe1-91cb-a5ab6ca650dd" />

---

## Page Edit

Wiki pages are edited using the standard **Redmine “Edit wiki page”** view.
In addition, the following workflow features apply:

- A **comment can be required** when saving a page.
- A **workflow status** (e.g. *Draft*) can be set after saving a new version.
- Pages can be saved as a **Draft**:
  - The content is stored temporarily **only in the edit view**
  - **No new wiki version is published**

<img alt="EditPage" src="https://github.com/user-attachments/assets/2fdf03ca-fad0-4258-a7e4-1cd47e401ef7" />

---

## Draft Created

A new draft version of the wiki page has been created.

<img alt="Draft" src="https://github.com/user-attachments/assets/2d6f1650-5f7c-489b-a6ef-99ae96f3df5e" />

---

## Start Approval

Start the approval workflow for the current draft.

<img alt="StartApproval" src="https://github.com/user-attachments/assets/13b0f31e-5cea-44df-ae9c-f6b9c59af682" />

---

## Grant Approval

An approver grants approval for the current step.

<img alt="GrantApproval" src="https://github.com/user-attachments/assets/bd26ea3b-a358-4c3e-98fc-3dc497b39037" />

---

## Approved – Step 1

The first approval step has been successfully approved.

<img alt="ApprovedStep1" src="https://github.com/user-attachments/assets/be44a9e7-6762-42d0-948c-014397ca2dce" />

---

## Released

All approval steps are completed and the page is released.

<img alt="Released" src="https://github.com/user-attachments/assets/2e45a5cb-298d-4045-b96f-ece2bd4a7aa4" />

---

## Publish Without Approval

Publish a wiki draft directly, without approval steps.

<img alt="Publish" src="https://github.com/user-attachments/assets/b928204f-46e5-4ad8-a90d-97e7fc602a38" />

---

## In Approval and Macros

The page is in approval state and workflow macros are visible.

- `{{rwa_status}}` Displays the current approval status as a visual badge.
- `{{rwa_revision}}` Shows the currently approved wiki revision number.
- `{{rwa_updated_at(relative)}}` Displays the last workflow update as relative time (e.g. *about 1 minute ago*).
- `{{rwa_diff}}` Provides a diff link between the current wiki version and the last approved version.
- `{{rwa_users}}` Lists all users involved in the approval workflow.

<img alt="InApproval" src="https://github.com/user-attachments/assets/f0decdd2-e4b1-4105-bf7a-0d74983f52ef" />

---

## My Page

To streamline the wiki approval process, the **My Page** dashboard provides the following views:

- **My Wiki Drafts**  – A personal overview of all wiki pages you have created or edited that are currently in an unreleased/draft state.
- **Wiki Approval Queue** – A dedicated task list showing all wiki pages awaiting your specific approval. 

<img alt="MyPage" src="https://github.com/user-attachments/assets/467142b3-f613-4c15-b82a-c662a4f0d674" />

---

## History Page

The wiki page history includes approval information and is implemented as a patch to the original wiki controller history.  
It loads approval data only for the displayed history entries to ensure working paging, follows the original dev‑safe logic to remain compatible with future Redmine versions, and adds **five additional approval‑related columns** to the history view.

<img alt="History" src="https://github.com/user-attachments/assets/e6f8feeb-473c-49df-9fd4-e9be657a548c" />

---

## Wiki Templates

Define reusable wiki page templates stored as regular wiki pages, organized by global scope, project, or role. When creating a new page, users are offered matching templates as a starting point based on their project and role context.

More info: [Wiki Templates](https://github.com/flowalchs/redmine_wiki_approval/wiki/Wiki-Templates)

<img alt="Template Page Structure" src="https://github.com/user-attachments/assets/d4e9f4e4-d732-40d6-b69a-50352e6664ec" />

<img alt="New Wiki Page" src="https://github.com/user-attachments/assets/f013e0ce-dc51-4266-9820-40b8131c7757" />

---

## Wiki List

A filterable, sortable overview of all wiki pages including their approval workflow status — based on the standard Redmine query system, like the issue list. Results can be grouped, saved as private or public queries, and are also available via the REST API.

More info: [Wiki List](https://github.com/flowalchs/redmine_wiki_approval/wiki/Wiki-List)

<img alt="image" src="https://github.com/user-attachments/assets/2c1ddf06-c125-437c-96cd-c1126eccc630" />