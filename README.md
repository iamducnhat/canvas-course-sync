# Canvas Course Sync

Canvas Course Sync saves assignments, course pages and announcements in a local folder your AI assistant can read. You can ask for help with a class without pasting the same material into every chat.

## Ask your AI assistant

[Sync your courses](#run-a-sync), then open the output folder in an AI assistant that can read local files. Here’s an example with a fictional design class.

> **You**
>
> What should I bring to the next critique? Check the brief and any announcements.
>
> **Assistant**
>
> Print both interface sketches before class. The brief asks for two, and Monday’s announcement says you’ll pin them up for discussion.

For help planning your week, try “I have two hours tonight. Across all my courses, what should I work on first?” Sync again before asking about recent changes. Check `_changes/latest.md` for any warnings about missing course data.

The [Codex skill](SKILL.md) and [macOS plugin](plugins/canvas-course-sync) let an assistant run the sync for you. The Python command below also works on its own.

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

<details>
<summary>Sample report for a deadline change</summary>

In this fictional course, the instructor moved the critique deadline from March 12 to March 15.

```text
## Changed

- [assignment] Design Systems: Interface critique | due 2027-03-15T17:00:00Z | updated 2027-03-02T10:00:00Z
  Previous: Interface critique | due 2027-03-12T17:00:00Z | updated 2027-03-01T09:00:00Z
```

</details>

## What gets shared

The sync command reads from Canvas and writes to the folder you choose. Check which course files you share with your assistant. Separate submission and discussion commands can post to Canvas, and optional integrations can send content to other services.
