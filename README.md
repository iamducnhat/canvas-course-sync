# Canvas Course Sync

Did the deadline move? Sync your Canvas courses to a local Git repository and compare the latest assignment with the version you saw last time.

The **Interface critique** deadline moved from **March 12 to March 15**. Here’s the Git diff for this sample assignment.

```diff
-    "due_at": "2027-03-12T17:00:00Z",
+    "due_at": "2027-03-15T17:00:00Z",
```

<details>
<summary>See the change in the sync report</summary>

This excerpt comes from a sync with fictional course data. Open `_changes/latest.md` to see the same fields for your courses.

```text
## Changed

- [assignment] Design Systems: Interface critique | due 2027-03-15T17:00:00Z | updated 2027-03-02T10:00:00Z
  Previous: Interface critique | due 2027-03-12T17:00:00Z | updated 2027-03-01T09:00:00Z
```

</details>

## Run a sync

Use Python 3.10 or newer and Git. The [sync script](scripts/sync_canvas.py) uses the Python standard library. You need a Canvas API token and your institution’s Canvas URL.

From a checkout of this repository, replace `https://canvas.example.edu` with your school’s address and run the following in Bash or Zsh. Enter the token at the hidden prompt. The parentheses keep the variable local to this run.

```bash
(
  set -e
  CANVAS_API_TOKEN=$(python3 -c 'import getpass; print(getpass.getpass("Canvas API token: "))')
  test -n "$CANVAS_API_TOKEN"
  export CANVAS_API_TOKEN
  python3 scripts/sync_canvas.py \
    --base-url https://canvas.example.edu \
    --out ../canvas-mirror
)
```

Use a dedicated, private output folder. By default the script initializes Git there and commits the contents, which may include grades, submissions and group membership. Keep tokens outside that folder. You can also use `--token-file` with a file only you can read.

## Check what changed

The first run records a baseline. Run the same command again to compare assignments, announcements, discussions, modules, pages, quizzes and file metadata with the previous snapshot.

```bash
cat ../canvas-mirror/_changes/latest.md
git -C ../canvas-mirror log --oneline
git -C ../canvas-mirror show --stat HEAD
```

Earlier reports live in `_changes/sync-*.md`. Course data lives in `courses/<course-id>/`. A sync can create a commit for the report alone, even when the course content is unchanged.

| To do this | Add this flag |
| --- | --- |
| Limit the sync to one or more courses | `--course-id 101` once per course |
| Download the files as well as their metadata | `--download-files` |
| Write the snapshot without committing it | `--no-commit` |

The [sync reference](references/canvas_sync_reference.md) lists the endpoints and output files. Run `python3 scripts/sync_canvas.py --help` for all options.

## Using an agent

The [Codex skill](SKILL.md) and [plugin](plugins/canvas-course-sync) describe the agent workflow. The sync above reads course data. Separate submission and discussion commands can post to Canvas, and optional integrations can send content to other services. Review the destination and content before using those features.
