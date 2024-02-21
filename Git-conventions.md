# Git conventions

To manage/edit/update and/or delete code within this repository. One must make take into account certain considerations. To edit the contents contained within the 'main' branch one must create 'pull requests' to manage these changes. Another must review these edits.

## Branch naming conventions

Branches should be named in the following manner:

- {application}/{type}/{workItemId}-{description}
- CulturalExchange/feature/SM17-update-landing-page-icons

These variables are defined in this manner

> `{application}`

The application the work item you are working on is (primarily-) related to.

> `{type}`

The type of issue, chosen from this tuple:

- `feature` - Relates to creating/updating a feature, for IMPROVING the codebase.
- `td` - Solving/improving a tech debt item.
- `bug` - Implementing a bugfix.
- `docs` - Improving general documentation such as portfolio and/or wiki.

> `{workItemId}`

The (Jira) ID of item that is being worked on.

> `{description}`
