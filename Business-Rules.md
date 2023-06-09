# Communication methods

- Discord pairing stations:
  - Meetings
    - Voice/video & screenshare
  - Coding together
- Slack
  - Providing updates, absences, planning
  - Voting
  - Backup notification
  - File sharing
-

# Standups

Purpose: This is a time for a brief update from team members on their statuses, to ask quick questions, and to sync us all on the same page. This is not a time to get into detailed issues that send us down rabbit holes. We can do that after we've finished with the updates and have a path forward.

After general Junior/Senior stand-up, we'll get together on Discord in a Pairing Station. The first instance on the calendar when we have time allotted for our Blue-Ocean project.

We'll be reviewing the project board and make sure we're on track for each issue.

Be prepared to discuss:

- What I did since our last meeting
- What I plan top do before our next meeting
- What I am blocked on

---

## Daily Retro

- 5 min meeting at the end of day
- Talking points:
  - what worked,
  - what didn't
  - ask for guidance
- Project board- update progress

---

### Handling missing or late team members?

- Communicate our absences to the team via Slack before-hand and communicate when we're going to make up the time/ work later. We just have to be flexible for our own schedules.

---

# GitHub workflow

## From the top!

Issue naming convention: [1-5 Difficulty Estimate] [Summary of ticket < 12 words]

### After ticket creation:

1. Go to _issues_ tab
2. Select the issue you want to work
3. On the right hand menu, assign yourself (and perhaps whoever you're pairing with)
4. Also on the right menu, select _create branch_
5. Name branch, e.g. rg/4-issue-name (please use lowercase initials and forward slash)
6. Click _create branch_
7. Copy the next window that comes up, it will look like this:

```
git fetch origin
git checkout -b rg/4-issue-name origin/rg/4-issue-name
```

8. Paste that into your terminal
9. Start working on your issue
10. Commit early, commit often

```diff
+ MERGE MAIN INTO WORKING BRANCH BEFORE PR

Example:
! git checkout main
! git pull
! git checkout rg/4-issue-name
! git merge main -m "merge main into working branch"

- Resolve any merge conflicts
```

### When you're ready to pull request:

1. Go to _pull requests_ tab
2. Click _new pull request_
3. Select your branch
4. Select _create pull request_
5. Add a description of what you've done
6. Add a reference to the issue you're working on, e.g. "closes #4" (the # will bring up a list of issues to select from)
7. Add a reviewer
8. Click _create pull request_
9. Wait for review
10. Make any changes requested
11. Repeat steps 9 and 10 until your reviewer approves
12. Click _merge pull request_
13. Click _confirm merge_
14. Delete your branch

---

### How will you handle your git workflow and ensure that everyone commits to it?  What standards and process will you use for code reviews and pull requests?

- All devs will have their assigned features/branches that they'll be working on, and will create pull requests _to the dev branch_ in github when they are ready to commit their feature.
- One dev will be identified to make pull requests to the main branch.

---

### How will we communicate feedback with team members?

- We're using Github projects to manage workload and status of each dev's work.

---

### How are we managing/assigning the work?

- Github projects.

---

### Project management

#### Kanban board

- Backlog
- User Stories
- In-Progress
- In-Review
- Waiting to merge
- Shipped

- Tickets- Always work from tickets. Reference your ticket ID ir URL in your Pull Request. Ask team for feedback on your PR before merging it.
- Giving / getting feedback is a critical skill and should not be avoided for the sake of 'writing more features'

### Testing your work

Unit testing is our responsibility and is a bare minimum with every pull requests. Aim to do more especially with end-to-end tests.
Aim for 20% of your time writing tests. Make it part of your code review process.
