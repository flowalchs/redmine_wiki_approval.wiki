Welcome to the redmine_wiki_approval wiki!
# Redmine Wiki Approval

This plugin adds an approval workflow to Redmine wiki pages.
Teams can review, approve and track wiki changes directly.

---

## Project Information

- [README](https://github.com/FloWalchs/redmine_wiki_approval/blob/main/README.md)
- [CHANGELOG](https://github.com/FloWalchs/redmine_wiki_approval/blob/main/CHANGELOG.md)
- [RELEASE](https://github.com/FloWalchs/redmine_wiki_approval/releases/latest)
 
---
## Support

Please use the GitHub issue tracker for questions

---

## Screenshots

### Project Settings

Configure the approval workflow at project level.  
Global defaults are defined by the administrator.  
Project-specific settings are only available if they are explicitly enabled at global level.

<img alt="ProjectSettings" src="https://github.com/user-attachments/assets/a6481e6b-0044-4e60-bb4e-d178bfea10bd" />

---

### Page Edit

Wiki pages are edited using the standard **Redmine “Edit wiki page”** view.
In addition, the following workflow features apply:

- A **comment can be required** when saving a page.
- A **workflow status** (e.g. *Draft*) can be set after saving a new version.
- Pages can be saved as a **Draft**:
  - The content is stored temporarily **only in the edit view**
  - **No new wiki version is published**

<img width="1017" height="695" alt="EditPage" src="https://github.com/user-attachments/assets/2fdf03ca-fad0-4258-a7e4-1cd47e401ef7" />

---

### Draft Created

A new draft version of the wiki page has been created.

<img width="1152" height="399" alt="Draft" src="https://github.com/user-attachments/assets/2d6f1650-5f7c-489b-a6ef-99ae96f3df5e" />

---

### Start Approval

Start the approval workflow for the current draft.

<img width="1148" height="439" alt="StartApproval" src="https://github.com/user-attachments/assets/13b0f31e-5cea-44df-ae9c-f6b9c59af682" />

---

### In Approval and Macros

The page is in approval state and workflow macros are visible.

- `{{rwa_status}}` Displays the current approval status as a visual badge.
- `{{rwa_revision}}` Shows the currently approved wiki revision number.
- `{{rwa_updated_at(relative)}}` Displays the last workflow update as relative time (e.g. *about 1 minute ago*).
- `{{rwa_diff}}` Provides a diff link between the current wiki version and the last approved version.
- `{{rwa_users}}` Lists all users involved in the approval workflow.

<img alt="InApproval" src="https://github.com/user-attachments/assets/f0decdd2-e4b1-4105-bf7a-0d74983f52ef" />

---

### Grant Approval

An approver grants approval for the current step.

<img width="1152" height="410" alt="GrantApproval" src="https://github.com/user-attachments/assets/bd26ea3b-a358-4c3e-98fc-3dc497b39037" />

---

### Approved – Step 1

The first approval step has been successfully approved.

<img width="1152" height="449" alt="ApprovedStep1" src="https://github.com/user-attachments/assets/be44a9e7-6762-42d0-948c-014397ca2dce" />

---

### Released

All approval steps are completed and the page is released.

<img width="1153" height="491" alt="Released" src="https://github.com/user-attachments/assets/2e45a5cb-298d-4045-b96f-ece2bd4a7aa4" />

---

### My Page

To streamline the wiki approval process, the **My Page** dashboard provides the following views:

- **My Wiki Drafts**  – A personal overview of all wiki pages you have created or edited that are currently in an unreleased/draft state.
- **Wiki Approval Queue** – A dedicated task list showing all wiki pages awaiting your specific approval. 

<img width="1125" height="585" alt="MyPage" src="https://github.com/user-attachments/assets/467142b3-f613-4c15-b82a-c662a4f0d674" />

---

### Publish Without Approval

Publish a wiki draft directly, without approval steps.

<img width="1101" height="495" alt="Publish" src="https://github.com/user-attachments/assets/b928204f-46e5-4ad8-a90d-97e7fc602a38" />

---

### History Page

The wiki page history includes approval information and is implemented as a patch to the original wiki controller history.  
It loads approval data only for the displayed history entries to ensure working paging, follows the original dev‑safe logic to remain compatible with future Redmine versions, and adds **four additional approval‑related columns** to the history view.

<img alt="History" src="https://github.com/user-attachments/assets/e6f8feeb-473c-49df-9fd4-e9be657a548c" />

