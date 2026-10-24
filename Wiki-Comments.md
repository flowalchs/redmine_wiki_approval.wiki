## Wiki Comments

Wiki Comments let you discuss a wiki page right where the content is. You can comment on a selected piece of text (**inline comment**) or on the page as a whole (**page comment**), reply to comments and mark a discussion as resolved once it is settled — similar to comments in Google Docs or Confluence.

<img alt="Wiki page with inline comments" src="images/wiki-comments/00-overview.png" />

Commented text is highlighted in yellow. Below the page you find all comments of the page, in the sidebar a short summary.

> Wiki Comments require Redmine 6.0 or higher.

### Comment on Selected Text

1. Select a word or a passage on the wiki page.
2. Click **Comment** below the selection.

<img alt="Select text" src="images/wiki-comments/01-select-text.png" />

3. Write your comment and click **Comment**. The usual formatting toolbar and the **Preview** tab are available.

<img alt="Inline comment form" src="images/wiki-comments/02-inline-comment-form.png" />

The selected text is now highlighted. The comment remembers the text and its context, so it stays attached to the right place even after the page has been edited.

### Comment on the Whole Page

For remarks that do not refer to a particular passage, click **Comment on this page** below the comments.

<img alt="Page comment form" src="images/wiki-comments/03-page-comment-form.png" />

### Read and Reply

Click a highlighted text to open its comment next to the text.

<img alt="Comment next to the text" src="images/wiki-comments/04-thread-popover.png" />

| Action               | Description                                                                         |
| -------------------- | ----------------------------------------------------------------------------------- |
| `‹` `›`              | Jump to the previous / next comment in the text                                     |
| Resolve (✓)          | Mark the discussion as resolved — shown on the first comment of a discussion only  |
| Reply                | Answer in the same discussion                                                       |
| `…` → Quote          | Reply and quote the comment, like quoting a note in an issue                        |
| `…` → Copy link      | Copy a link that opens this comment                                                 |
| `…` → Edit / Delete  | Change or delete your own comment                                                   |
| `#1`                 | Number of the comment on this page, links to the comment                            |

Press `Esc` or click anywhere else to close the comment.

### Open and Resolved Comments

All comments of the page are listed below the page content, newest first or oldest first depending on your preference **My account → Display comments**.

<img alt="Open comments" src="images/wiki-comments/05-comments-open.png" />

| Tab        | Shows                                                   |
| ---------- | ------------------------------------------------------- |
| `Open`     | Discussions that still need an answer or a change       |
| `Resolved` | Settled discussions                                     |
| `All`      | Everything                                              |

Resolved comments are split into **Resolved in this revision** — what was settled with the current version of the page — and **Resolved in earlier revisions**.

<img alt="Resolved comments" src="images/wiki-comments/06-comments-resolved.png" />

Click **Reopen** on a resolved comment if the topic comes up again.

With **Show inline comments** you can hide the yellow highlighting to read the page without distraction. Your choice is remembered in your browser.

### Comments and Page Versions

Every comment belongs to the version of the page it was written for. When you look at an **older version** of a page, you see the comments as they were at that time:

- Comments written for a later version are not shown — a note tells you how many there are.
- Comments that were resolved later are still shown as **open**.

If the commented text has been removed or changed in a later version, the comment cannot be highlighted any more. It stays in the list with the note *The commented text was not found in this version* and a link to the version it was written for.

Open comments do not expire. They stay until someone resolves them, no matter how many versions have been saved in between.

### Sidebar

The sidebar shows how many comments are open and how many were resolved, and who has open comments. Click a line to jump straight to the first matching comment in the text.

<img alt="Sidebar" src="images/wiki-comments/07-sidebar.png" />

### Link to a Comment

Every comment has a number on its page. Use it to link to a comment from an issue, another wiki page or anywhere else:

```
[[Recipe guidelines#comment-1]]
```

The link opens the page, scrolls to the commented text and opens the comment.

### Activity

Comments appear in the project activity under **Wiki comments**. Enable the checkbox in the activity sidebar to see when comments were added, resolved or reopened.

<img alt="Activity" src="images/wiki-comments/08-activity.png" />

### Email Notifications

Notifications are sent to the same users as for the approval workflow — project members according to their email settings, watchers of the page, the author of the page and the users of the approval workflow — and additionally to everyone who wrote in the discussion.

The administrator enables them in **Administration → Settings → Email notifications**:

| Notification                         | Sent when                         |
| ------------------------------------ | --------------------------------- |
| `Wiki comment added`                 | A comment or reply is added      |
| `Wiki comment resolved or reopened`  | A discussion is resolved or reopened |

<img alt="Email notifications" src="images/wiki-comments/11-email-notifications.png" />

### Settings

**Wiki comments enabled** can be switched on in the plugin settings — globally or *Configurable per project*. In the latter case the project setting is found under **Project → Settings → Wiki approval**.

<img alt="Plugin settings" src="images/wiki-comments/09-plugin-settings.png" />

### Permissions

| Permission             | Description                                                     |
| ---------------------- | --------------------------------------------------------------- |
| `View wiki comments`   | See highlighted text, comments, sidebar and activity            |
| `Add wiki comments`    | Comment, reply, resolve and reopen; edit and delete own comments |
| `Manage wiki comments` | Edit and delete comments of other users                         |

<img alt="Permissions" src="images/wiki-comments/10-permissions.png" />

### Text Editing

The comment fields behave like the notes of an issue and use what your Redmine version provides:

| Redmine | Continue lists with Enter | Indent selected lines with Tab / Shift+Tab | Paste tables |
| ------- | ------------------------- | ------------------------------------------ | ------------ |
| 6.0     | –                         | –                                          | –            |
| 6.1     | ✓                         | –                                          | –            |
| 7.0     | ✓                         | ✓                                          | ✓            |

> Tab indents only when text is selected (Markdown). Without a selection, Tab moves to the next field as usual.

### REST API

Comments can be read, added, changed, resolved and deleted via the REST API.
[API docs](https://flowalchs.github.io/redmine_wiki_approval/)

```
GET    /projects/<project>/wiki_approval/<page>/comments.json
POST   /projects/<project>/wiki_approval/<page>/comments.json
PATCH  /projects/<project>/wiki_approval/<page>/comments/<id>.json
DELETE /projects/<project>/wiki_approval/<page>/comments/<id>.json
PUT    /projects/<project>/wiki_approval/<page>/comments/<id>/resolve.json
```
