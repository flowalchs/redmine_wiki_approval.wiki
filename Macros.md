## Macros

Wiki macros display information of the approval workflow directly inside a wiki page:

| Macro                          | Description                                                              |
| ------------------------------ | ------------------------------------------------------------------------ |
| `{{rwa_status}}`               | Current approval status as a badge, `{{rwa_status(text)}}` as text       |
| `{{rwa_revision}}`             | Currently approved wiki revision number                                  |
| `{{rwa_updated_at}}`           | Last workflow update, `{{rwa_updated_at(relative)}}` as relative time (e.g. *about 1 minute*) |
| `{{rwa_diff}}`                 | Diff link between the current version and the last approved version     |
| `{{rwa_users}}`                | Users involved in the approval workflow                                  |

Options of `{{rwa_users}}`:

| Option      | Description                                         |
| ----------- | --------------------------------------------------- |
| `starter`   | Include the user who started the workflow          |
| `step=n`    | Only the approvers of step *n* (`step=0`: no approvers) |
| `note`      | Show the comments                                   |
| `userimage` | Show the avatars                                    |
| `userlink`  | Link the user names                                 |
| `status`    | Show the status of each approver                    |
| `mouseover` | Show details on mouse over                          |
| `approved`  | Only approved steps                                 |

Example: `{{rwa_users(starter,step=0,note,userimage)}}` shows the starter of the workflow with the comment and the avatar.

The page below is in approval and shows the macro code together with the rendered result.

<img alt="Wiki approval macros" src="images/macros/macros.png" />
