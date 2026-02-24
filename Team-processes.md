All processes below are only for the INFO development team.

## Scrumban
We are doing a mix of scrum and Kanban
- 3x standup per week
- 1 refinement per week
- we plan milestones (and keep space for unexpected things) so little ad hoc work
- 1 retro per 4 or 6 weeks.
- no sprints, so no sprint planning
- Weekly Sync meeting with some technical people for JII (incl US based JIIers). Mostly technical alignment but sometimes looks like a demo as well.

## Standup
* 3 times per week, see agenda. 
* If you can't join, please leave a message (incl update) in Slack
* Monday-standup starts with Team planning (holidays) update

## Ready process and picking up work
Since we are doing Scrumban, the Ready column is constantly filled with new work. Most stories are refined in the weekly refinement, that is organised by the PO. If you have other things to refine (technical stories, tech debt), please create a story and notify PO.

Ready work that is part of the current milestone can be picked up **from the top** of the Ready-column (it's sorted by the PO).

## UX check procedures
The UX check (User Experience check) validates that the issue was developed according to the (static) UX design + is a check to check UX in real practice.

In Refinement: add label "Needs UX check” when appropriate.

UX check flow:
1. After developing the story: developer moves it to “In Testing” lane and assigns UX'er (+ optionally notifies)
2. 1. If UX check is done + all good: UXer removes label and adds Comment like: “UX check Done! You are the best!”
   2. If UX check is done + fix needed: UXer adds label “UX fix needed” and adds Comment about UX check details. When fix is applied: add label "Needs UX check” and notify UXer for retest.
3. In general the Tester (not the UXer) is responsible for moving the issue to "Done", unless the story has the "Approvedbytester" label. It needs to be put on Done by the UXer then.

## Test procedure
One step in the [DoD](https://github.com/Jan-IngenHousz-Institute/open-jii/wiki/Definition-of-Done-%E2%80%90-DoD) process is Testing. Testing is a responsibility of the (full) Development team, not only that of the Testing engineer/QA engineer. The team decides who should test what. Once a person is testing, this is the communication-process for it:

In Refinement: add to description if the story should not be tested by the Tester/QA engineer but by someone else.

When a issue/story can be tested:
- developer moves item to "In Testing" lane and assigns the persons who should test this

When an issue is found:
- if no clear bug:
  - discuss with Proxy PO Oebe
  - notify developer via #jii-team and @mention developer
  - if final decision: put in Comment in github
- if clear bug about a issue/story that was very recently developed
  - Add Comment about finding(s) to issue, mention the developer in this comment and make sure he's assigned to it. If first test round is completed: move issue to "In Progress" lane
  - Developer fixes issues and asks for retest (via Comment or Slack) and moves issue to "In Testing" lane.
- if clear bug about a issue/story that was developed longer time ago:
  - add new issue (type: bug) to same Epic & Milestone in "Ready" lane
  - mention original story ID (#123) at top of description
  - notify developer through assigning the issue to them

If the issues is completely approved by the tester but the UXcheck/UXfix/UXretest is still open, add the "Approvedbytester" label to indicate that the Test is done and the item can go to Done once the UX is approved as well.

## Deploy process
In general we want to release fast and often - even to PROD - and to communicate towards dev-team and openJII (incl Customer Support) about this. No acceptance test by JII is needed.

The guidelines below are about 'regular' releases, not about hotfixes (TBD).

### Development environment (DEV)
Deploying to DEV is important because:
- a tester/developer can start testing
- a UXer can do the UX checks (if they haven't been done via screensharing local yet)
- a PO can take a sneak preview of the functionality.

After every merge of a PR a message is sent to DevOps/Lead-SEs to ask for a manual approval.
When they approve, a new release to DEV is started, which takes on average around 17 minutes depending on what changes you have. When the deploy started, a message in #jii-team (INFO Slack) is posted manually so the team knows there was an update.

### Production environment (PROD)
Deploying to PROD is important because we want the users to be able to use our newly developed features/fixes. Next to the immediate value it brings, it's the final test: usage by users. Any user-feedback can be processed quickly since the features are still top-of-mind for developers.

Most deploys have no downtime, so they can be done during the business day and unannounced.  Deploys that have expected downtime should be planned with PO and JII. 

A release to PROD needs a manual trigger by DevOps/Lead-SEs this person - the in situo Release Manager -  is responsible for (overseeing) a good release and communication - parts can be delegated to others of course.
* By default the last commit of dev is released to Prod, but it is possible to choose an earlier one. For instance when last commit wasn't stable or tested.
* The Release Manager does a check on the [project board](https://github.com/orgs/Jan-IngenHousz-Institute/projects/1) if any untested/unfixed code will go to Prod. If so: he checks with the tester and PO is this is okay.
* The Release Manager sends a message to #jii-team (INFO Slack) that a Prod deploy is running. (will be automated soon)
* If something unexpected happens during these deploys, like downtime, the team and JII should be notified immediately.
* A full deploy takes on average around 17 minutes.
* On the day of the deploy a message in #openii (JII-Lab Slack) is posted by Dominik so the JII team knows there was an update and which features are included. Larger updates need an update in the Documentation changelog as well: https://docs.openjii.org/docs/introduction/changelog-release-notes





**Logs of releases**
- PROD: https://github.com/Jan-IngenHousz-Institute/open-jii/actions/workflows/production-release.yml
- DEV: https://github.com/Jan-IngenHousz-Institute/open-jii/actions/workflows/dev-release.yml

## GitHub projects best practices
- Remove yourself from Done stories, unless you want to say something about it in the standup. By removing yourself from the Done story, the Story-counter in the filterbar will show the number of things you/teammates are working on, so it acts as a Work-In-Progress (WIP) counter. In general we should minimize WIP.
- we estimate all stories in SPs. Since the team is relatively new/changing new team members can use 1 SP = 1 manday (of an average dev/tester) as a guideline. Estimations are used by the PO to determine priority (Business value vs Effort), for rough planning of milestones and administration of subsidies. We know that estimates are uncertain, but it's always better then no estimate.
- While preparing(!) stories, the PO and UXer keep their issues on the Backlog lane (not In Progress)
- Processes around testing and uxchecking are describe at the top of this page.

## Documentation updates
- Open Visual Studio Code and create a new branch, like chore/docs
- Change your texts and test locally `pnpm --filter ./apps/docs dev` on http://localhost:3010/docs/introduction/overview
- create a branch from Main, for instance: chore/docs-v12
- Commit via VS Code, example: `chore(docs): new onboarding procedure`
- Go to GitHub, lookup new branch, create Pull Request name it: `chore(docs): new onboarding procedure`, in description: check 'chore' with a x, add a description and strip all unneeded texts
- enable auto-squash
- wait for approval from team member(s)
- Ask DevOps to deploy - this deploy is not linked to the platform.
- Test and ask for deploy to PROD

