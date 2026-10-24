## Page Edit and Drafts

Wiki pages are edited using the standard Redmine **Edit** view of a wiki page.
In addition, the following workflow features apply:

- A **comment can be required** when saving a page.
- **Draft** — the new version is saved with the workflow status *Draft*. It is not published until it is released by the approval workflow or published directly.
- **Save draft** — saves the content temporarily **only in the edit view**:
  - **No new wiki version** is created
  - The next time the page is edited, the saved draft is loaded
  - **Load previous version** loads the content of the current version into the editor instead of the draft

<img alt="Edit page" src="images/page-edit/edit-page.png" />

### Draft Created

After saving, a new draft version of the wiki page exists. The link **Published version** switches to the last published version, the badge shows the workflow status of the displayed version.

From the actions menu (**…**) the approval workflow can be started for the draft.

<img alt="Draft created" src="images/page-edit/draft.png" />

Continue with the [Approval Workflow](https://github.com/flowalchs/redmine_wiki_approval/wiki/Approval-Workflow).
