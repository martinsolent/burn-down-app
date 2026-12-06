<p align="center">
  <img src="banner.svg" alt="Sprint burn down: task board, burn down charts and contribution tracking for student teams" width="100%">
</p>

# Sprint burn down

A burn down chart and task board for student teams. It follows the Scrum pattern: a team of six, three sprints, and a chart that shows how much work is left. It runs in the browser, so there is nothing to install. The whole tool is one file, `index.html`, and your team's data is saved inside that file.

**Start here:** the [About page](https://martinsolent.github.io/burn-down-app/about.html) has two videos (an introduction to Agile and Scrum for anyone new to them, and a walkthrough of the tool), a short overview, further reading and the launch and download buttons. To use the tool, download `index.html`, put it in your team's repository and open it from your own copy.

[Open the About page](https://martinsolent.github.io/burn-down-app/about.html) | [Download index.html](https://github.com/martinsolent/burn-down-app/raw/main/index.html)

### Downloading index.html

Clicking `index.html` in the file list opens it as source code, and the raw link shows plain text. Neither gives you a working copy. Use one of these instead:

- On the About page, press **Download index.html**.
- On the repo page, open `index.html` and press the download icon above the code (**Download raw file**).
- Right-click the download link above and choose **Save link as**.

Save it as `index.html`, with the `.html` ending, then commit it to your team's repository. To use it, open the saved file in Chrome or Edge from your own cloned copy.

The three sprints are:

1. Requirements
2. Proof of concept
3. Minimum viable product, presented at the end of sprint 3

Sprint names and lengths can be changed in Setup. Each sprint can run for a different number of weeks.

## What it shows

- A task board for each sprint, with an owner and a size in story points on every task.
- A burn down chart for each sprint, with an ideal line to compare against.
- A weekly grid of points finished by each person, so your tutor can see that everyone is contributing.
- An overview of all three sprints.
- A Guide tab inside the tool with the routine below.

## What are story points?

Story points are how Scrum teams measure the size of a task. A point is not an hour. It is a rough score for how much work a task is, taking in how long it will take, how tricky it is and how much you are unsure about. A small task gets a low number and a big one gets a high number.

The tool offers 1, 2, 3, 5, 8 and 13. The gaps widen on purpose, because the bigger a task is, the less exactly you can judge it. If you are debating whether something is a 6 or a 7, pick 5 or 8 and move on.

A rough way to start:

- **1 or 2:** a small job, such as writing up interview notes or fixing a label.
- **3 or 5:** a decent piece of work, such as drawing a set of wireframes or building one screen.
- **8 or 13:** a big task. If you score something 13, try splitting it into smaller tasks.

Agree the scale as a team in your first meeting. Choose one small task you all understand and call it a 1 or a 2, then size everything else against it. The numbers only need to mean the same thing to everyone on your team.

Points are what the chart counts. The total of all the points in a sprint is the amount of work to burn down, and a task's points come off the line when it moves to Done. Keeping the scores consistent is what makes the chart useful, so a few badly sized tasks will not wreck it, but a team that gives everything a 1 will see the line drop in odd jumps.

Points measure the size of the work, not who did it or how hard they tried. Two people can finish the same 3-point task in different times, and that is fine.

## Getting it

1. One person downloads `index.html` and adds it to your team's private repository, where all six of you are contributors.
2. Commit and push it. Everyone else pulls the repository.
3. To use it, open `index.html` from your own copy of the repository in a browser.

## First meeting

1. Open **Setup** and enter the project name, the start date, the length of each sprint and the six names. Roles such as Scrum Master or Product Owner are optional.
2. Open **Sprint 1**, write the sprint goal, and add every task the team agrees to do. Give each task an owner and a size in story points.
3. Press **Save to index.html**, then commit and push.

Plan the whole sprint now. The more you plan on day one, the more honest the chart is. Points are a rough guide to size, explained above under *What are story points?*

## How saving works

Your team's data lives inside `index.html`, in a block near the top of the file. Pressing **Save to index.html** rewrites that block, so git sees a change like any other edit.

- In Chrome or Edge, the first time you save you choose your copy of `index.html`. After that it saves straight into the file.
- In other browsers, Save downloads a new `index.html`. Replace the one in your repository folder with it.

The button turns green when you have unsaved changes. If you close the page with unsaved changes, the browser warns you, and the tool keeps a draft that it offers back the next time you open the file.

## The routine

1. **Pull** the repository to get everyone's latest work.
2. Open `index.html`, make your changes, and press **Save to index.html**.
3. **Commit and push.**

Do this in small steps, and push at the end of each work session. If a teammate's changes arrive while the page is open, the tool warns you before it saves over them. After a pull, reload the page.

Day to day:

- Move a card to Done on the day the work is finished. The chart drops on that date.
- If you log something late, edit the task and set the real done date.
- If the team adds work part way through a sprint, add it as a new task. The line goes up. That is normal, and worth talking about at the review.

## If git reports a conflict

The data block has one task on each line, so changes to different tasks merge on their own. A conflict only appears when two people change the same task, or the same sprint notes, between pulls.

When it happens, git marks the lines in `index.html` with `<<<<<<<`, `=======` and `>>>>>>>`. Open the file in a text editor, keep the version you want for each marked line, delete the marker lines, and save. Then reload the page and commit the result.

## Stand-ups with your tutor

The Scrum Master pulls the repository, opens `index.html`, and shows it on screen. A good order is:

1. The **Overview**, to see where all three sprints stand.
2. The current sprint, for its burn down and board.
3. The **Contribution** tab, to see who has finished what each week.

For each person, say what they finished since last time, what they will do next, and what is blocking them.

## End of each sprint

Hold the review on the last day. Use the notes box at the bottom of the sprint for what you showed the client, what went well, and what to change. Then plan the next sprint. Sprint 3 ends with the minimum viable product, which the team presents.

## Backups

**Save and share**, then **Export backup**, gives you the whole project as a JSON file. **Import backup** loads one, or you can drag the file onto the page. Importing replaces what is on screen, so press Save afterwards if you want it written into `index.html`. You don't need backups for the routine above, but a spare copy is handy before a big change.

## Notes for tutors

- The Contribution tab marks a finished week with nothing completed as a red zero, and lists anyone with no tasks in a sprint that has started. Treat these as a reason to ask, not as a verdict. Someone may be partway through a large task.
- Points show the size of the work, not the effort someone put in.
- The commit history of `index.html` shows when each update was made and by whom, which can help when you look at contributions across the weeks.
- To look at a team's work away from a stand-up, pull their repository and open `index.html`.

## Files

- `index.html`: the tool and your team's data, in one file.
