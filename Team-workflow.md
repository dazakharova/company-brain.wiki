# Team workflow

### Tasks

- Assign yourself to an issue before starting and move it to `In progress`.
- Check dependencies before starting implementation.
- Record blockers and important decisions in the issue.

### Branches

- Use a separate branch for each task, created from an up-to-date main.
- Name branches `<issue-number>-<short-description>`, for example:
  `42-electron-foundation`.
- Keep changes focused on the task.
- Include `Closes #<issue-number>` in the PR description when the PR completes the task, for example `Closes #42`. This links the PR to the issue and automatically closes it when merged into `main`.
### Pull requests

- All changes to main go through a pull request. Do not push directly to main.
- Link the issue and briefly describe the changes and how they were verified.
- At least one other teammate must approve before merging.
- Everyone is encouraged to review and leave comments.
- Address requested changes and ensure available automated checks pass before merging.
- Delete the task branch after merging and update the issue status.

### Shared responsibility

- Update relevant documentation when behaviour or setup changes.
- Discuss changes to shared interfaces, database structure, or dependencies with affected teammates.
