## Approval Workflow

A draft version of a wiki page (see [Page Edit and Drafts](https://github.com/flowalchs/redmine_wiki_approval/wiki/Page-Edit)) is released by one or more approval steps. Each step contains users or groups:

- **AND** – all users of the step have to approve
- **OR** – one approval is enough

The steps are processed one after another. When the last step is approved, the version is **released** and shown to all readers.

### Start Approval

Open **… → Approval workflow** on the draft, enter a comment and add the approvers per step.

<img alt="Start approval" src="images/approval-workflow/start-approval.png" />

### Grant Approval

An approver of the current step opens the page and chooses **… → Grant approval**, or **Forward approval** to hand the step over to another user. The sidebar shows the starter and all approvers with their status.

<img alt="Grant approval" src="images/approval-workflow/grant-approval.png" />

### Approved – Step 1

The first approver of step 1 has approved, with the comment shown below the name. Because step 1 is an *AND* step, the second approver still has to approve before step 2 starts.

<img alt="Approved step 1" src="images/approval-workflow/approved-step-1.png" />

### Released

All approval steps are completed and the version is released. If a newer draft exists, **View draft** switches to it.

<img alt="Released" src="images/approval-workflow/released.png" />

### Publish Without Approval

If no approval is required for the page, a draft can be published directly with **… → Publish wiki draft**.

<img alt="Publish wiki draft" src="images/approval-workflow/publish.png" />

### See also

- [Macros](https://github.com/flowalchs/redmine_wiki_approval/wiki/Macros) – show the workflow inside wiki pages
- [My Page](https://github.com/flowalchs/redmine_wiki_approval/wiki/My-Page) – your drafts and approvals
- [History Page](https://github.com/flowalchs/redmine_wiki_approval/wiki/History) – workflow of every version
