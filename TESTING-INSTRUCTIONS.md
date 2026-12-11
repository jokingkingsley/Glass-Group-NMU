# NMU Program Operations — Testing Instructions

**Test site:** https://glass-group-nmu-production.up.railway.app
**Code (GitHub):** https://github.com/jokingkingsley/Glass-Group-NMU

The test site uses a separate Airtable **testing copy** with fictional data only. Feel free to create and change things. Please enter no real names, families or partner details.

## Test accounts

Sign in on the test site with the account for the role you want to test. Please don't change these passwords; other testers share them.

| Role | Email | Password |
| --- | --- | --- |
| Administrator | *(given in the submitted one-pager)* | *(given in the submitted one-pager)* |
| Program Manager | *(given in the submitted one-pager)* | *(given in the submitted one-pager)* |
| Employee | *(given in the submitted one-pager)* | *(given in the submitted one-pager)* |

Passwords for these test-only accounts are kept out of this public repository.

## What to try with each role

Test the Program Manager first: it creates the program and gives the Employee a task.

**Program Manager — the main workflow (about 5 minutes)**
1. **Programs → Create program.** Choose the *NonYMCA · Learn to Swim* template, a start date about 3 weeks away, and the Employee test account as a team member.
2. Open the new program. On **Tasks** and **Timeline**, check that tasks have owners and due dates, and none starts out overdue.
3. Open a task and, under **Task owners**, add the Employee test account, then save. (Template tasks are assigned by job role, so this gives the Employee a task to test.)
4. Open a task that isn't marked **Blocked**, set it to **Completed**, and watch the program's progress go up. Blocked tasks wait for earlier steps.
5. **Templates → Edit template:** add a task and remove one, then save. Existing programs keep their tasks.
6. On the program, **Move to trash**, then restore it from **Programs → Trash**.
7. Check that **Airtable data** and the admin parts of **Settings** aren't shown.

**Employee**
1. Open **My tasks** and update the task the Program Manager gave you (status or a note).
2. **Notifications → New message:** send a message to the Program Manager.
3. Check that you can't edit a task that isn't yours, that **Templates** can be viewed but not edited, and that **Airtable data** and admin settings aren't available.

**Administrator**
1. **Settings (Admin settings):** create a fictional teammate account, then turn its access off.
2. **Airtable data:** browse the tables (read-only) and click **Check tables and fields**; nothing should be missing.
3. Open any program; admins can see and manage every program.

## Reporting a problem

Send the team the role you used, what you did, what you expected, and what happened (a screenshot helps).
