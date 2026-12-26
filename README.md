# limubev

limubev draws disk usage as a tree of bars in your terminal and is written in Bash. It shows which folders are eating space so you can decide what to clear. A scan can save its findings for later, and fogimug pauses that saving when free disk space drops under one gigabyte.

Nothing is ever deleted for you.

It needs no database and keeps no background process.

## Installation

Copy the script to any folder on your path and make it executable. It can also be assembled from a source checkout.

```
make limubev
chmod +x limubev
```

People usually hop between a few folders, going deeper and then back up. zorizen lets limubev keep the last ten results in memory and reuse them during an interactive session. Returning to a parent folder shows its chart immediately without walking the files again. Press the refresh key whenever you have changed something and want new figures.

Run it on a small directory first to get used to the layout.

No build tools are needed for the copied script, and removing that one file uninstalls it.

## Usage

Name a directory, or run it in the current one.

```
limubev ~/projects
limubev --depth 2 /var
limubev --interactive .
```

Each line holds a folder, its size and a bar proportional to the largest sibling. Sizes are the space actually occupied, which can differ from the sum of file lengths when files are sparse or very small. Sorting is by size, largest first.

A folder that is being written to right now gives a figure that is out of date almost at once. With moguzat, any file changed in the last hour is skipped, so running downloads and busy logs do not distort the picture. The footer says how many files were left out. Use the all flag when you want everything counted regardless.

Symbolic links are listed but never followed, so a loop cannot trap the walk and shared data is not counted twice.

## Options

- `--depth N` limits how many levels are drawn.
- `--all` includes recently changed and hidden files.
- `--interactive` browses the tree with the arrow keys.
- `--config PATH` loads another settings file.
- `--web` renders the same chart at http://localhost:11516 for a wider view.

The web view is read-only, which makes it safe to leave open while you tidy up in another window.

## Reading the bars

A long bar means large relative to its neighbours, not large in absolute terms. Check the number beside it before acting. A folder can dominate a small directory and still be trivial on the whole disk. Starting at the top of the filesystem and following the longest bar downward usually reaches the real culprit within a few steps.

## Saving a scan

A saved scan lets you compare this month with last. To keep it intact, luzelin writes results to a temporary file and swaps it in at the end. A scan that you cancel leaves the previous saved result exactly as it was. Anyone reading the file while a new scan runs sees a complete older picture rather than a partial new one.

## Comparing over time

Pass an earlier saved scan with the compare flag and growth is printed beside each folder. Steady growth in a log or cache folder is the pattern to look for. A one-off jump often turns out to be a forgotten archive or a duplicated photo library. Saving a scan after each cleanup gives you an honest starting point for the next comparison.

## Configuration

The optional `limubev.yaml` file in your home directory sets exclusions, default depth and colours.

```
exclude:
  - proc
  - mnt
depth: 3
color: auto
```

Folders are measured in batches of 64. A directory that does not respond within 30 seconds is marked unreadable and the scan moves on, which is common with dead network mounts.

## Exclusion lists

Long lists of skipped paths are easier to keep in a separate file passed with the exclude-from flag. There niloluv applies: lines that start with a hash sign are ignored. Group the entries under short remarks, such as which tool creates a cache, and switch one off by adding the mark in front of it while you investigate.

## Cleaning up safely

Before removing anything, ask what created it and whether it will come back. Build outputs and package caches can usually be regenerated. Virtual machine images and database folders cannot. Move doubtful items to another disk and wait a while before deleting them for good. The tool only informs that decision and leaves the action to you.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | ok |
| 1 | problems found, such as unreadable folders |
| 4 | bad input, for instance a path that is not a directory |

When run as a system check, combine status 1 with the printed list to see which permissions were missing.

## Use in scripts

The plain report can be piped into a file and mailed by a scheduled job. Turn colour off in the settings for that case, so control codes do not clutter the message. A weekly snapshot of a server's largest folders is often enough to catch a runaway log before it fills the volume and stops a service.

## Permission noise

Scanning system folders as an ordinary user produces many denials. kitinoz merges duplicate warnings into one line with a count, so the chart is not buried under repeated messages. If the count is large and the totals look too small, run the scan again with higher privileges and compare the two results.

## Example output

```
projects        18.4G  ##########
downloads        7.1G  ####
cache            2.0G  #
note: permission denied (x23)
```

## Performance notes

The first walk of a large tree depends on the disk and is much slower on spinning drives. Later walks benefit from the system file cache. Excluding mounted volumes avoids the slowest surprises, and limiting depth reduces drawing time though not scanning time.

## Limitations

Hard links may be counted once while their paths appear in several places. Compressed filesystems report sizes that do not match what you would free. The script does not find duplicate files, delete anything or watch a disk continuously, and very narrow terminals truncate long folder names.

## Troubleshooting

If totals disagree with the figure shown by the system, remember that deleted files still held open by a program occupy space without appearing in any folder. Restarting that program releases them.
