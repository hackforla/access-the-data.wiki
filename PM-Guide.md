# PM GUIDE

Hey, thanks for volunteering to be a PM on Access the Data.  We really believe in the power of data and its ability to assist communities working towards equity.  Huzzah for activism! 

This document has been written to help serve as a resource for PMs specifically working on Access the Data.  It is important to note that no two projects are alike, and you will not manage two projects exactly the same.

That being said, welcome!  And here’s what you need to know.

- [**MAIN DUTIES**](https://github.com/hackforla/access-the-data/wiki/PM-Guide#1-main-duties)
  - [**Managing Work**](https://github.com/hackforla/access-the-data/wiki/PM-Guide#11-managing-work)
    * [GitHub and the Kanban Board](https://github.com/hackforla/access-the-data/wiki/PM-Guide#111-github-and-the-kanban-board)
    * [Creating issues](https://github.com/hackforla/access-the-data/wiki/PM-Guide#112-creating-issues)
    * [Closing Issues](https://github.com/hackforla/access-the-data/wiki/PM-Guide#113-closing-issues)
    * [Issue Templates](https://github.com/hackforla/access-the-data/wiki/PM-Guide#114-issue-templates)
  - [**Project Planning**](https://github.com/hackforla/access-the-data/wiki/PM-Guide#12-project-planning)
    * [Onesheet / roadmapping](https://github.com/hackforla/access-the-data/wiki/PM-Guide#121-onesheet--roadmapping)
    * [Running retrospectives](https://github.com/hackforla/access-the-data/wiki/PM-Guide#122-running-retrospectives)
    * [Planning "sprints"](https://github.com/hackforla/access-the-data/wiki/PM-Guide#123-planning-sprints)
    * [Updating project information](https://github.com/hackforla/access-the-data/wiki/PM-Guide#124-updating-project-information)
  - [**Managing Meetings**](https://github.com/hackforla/access-the-data/wiki/PM-Guide#13-managing-meetings)
    * [Scheduling](https://github.com/hackforla/access-the-data/wiki/PM-Guide#131-scheduling)
    * [Agendas](https://github.com/hackforla/access-the-data/wiki/PM-Guide#132-agendas)
    * [Leading Meetings](https://github.com/hackforla/access-the-data/wiki/PM-Guide#133-leading-meetings)
  - [**Managing the Team**](https://github.com/hackforla/access-the-data/wiki/PM-Guide#14-managing-the-team)
    * [Onboarding/offboarding](https://github.com/hackforla/access-the-data/wiki/PM-Guide#141-onboardingoffboarding)
    * [Posting open roles](https://github.com/hackforla/access-the-data/wiki/PM-Guide#142-posting-open-roles)
- [**TEAM LAYOUT**](https://github.com/hackforla/access-the-data/wiki/PM-Guide#2-team-layout)
- [**TOOLS**](https://github.com/hackforla/access-the-data/wiki/PM-Guide#3-tools)
- [**RESOURCES**](https://github.com/hackforla/access-the-data/wiki/PM-Guide#4-resources)




<br><br><br>
## 1. MAIN DUTIES
At the time of this writing, the PMs meet every Monday at 5pm PT.  We try to keep meetings to 50 minutes or less.  The agenda for these meetings can be found [here](https://github.com/hackforla/access-the-data/issues/258).

The primary duties the PM team performs are:

   1.1 [Managing Work](https://github.com/hackforla/access-the-data/wiki/PM-Guide#11-managing-work) <br>
   1.2 [Project Planning](https://github.com/hackforla/access-the-data/wiki/PM-Guide#12-project-planning) <br>
   1.3 [Managing Meetings](https://github.com/hackforla/access-the-data/wiki/PM-Guide#13-managing-meetings) <br>
   1.4 [Managing the Team](https://github.com/hackforla/access-the-data/wiki/PM-Guide#14-managing-the-team) <br>




<br><br>
### 1.1 Managing Work
   _1.1.1 [GitHub and the Kanban Board](https://github.com/hackforla/access-the-data/wiki/PM-Guide#111-github-and-the-kanban-board) <br>_
   _1.1.2 [Creating issues](https://github.com/hackforla/access-the-data/wiki/PM-Guide#112-creating-issues) <br>_
   _1.1.3 [Closing Issues](https://github.com/hackforla/access-the-data/wiki/PM-Guide#113-closing-issues) <br>_
   _1.1.4 [Issue Templates](https://github.com/hackforla/access-the-data/wiki/PM-Guide#114-issue-templates) <br>_




<br>

#### 1.1.1 GitHub and the Kanban board

Every project at Hack for LA is managed on **GitHub**.  GitHub is a software development platform.  Users can set up a working environment, called a **Repository**, or **Repo** for short, where they can post the code they are developing for a program.  Other programmers can view their code and make comments or even make adjustments or contributions to their code.

Developers are not the only people who can use GitHub, though.  GitHub also offers a project board function, also called a **Kanban**.  In its simplest form, a Kanban is a layout of all work that needs to be done, that is currently being worked on, and that is complete.  Here is what a very basic Kanban looks like:

<img width="1217" alt="Screen Shot 2023-04-19 at 16 09 05" src="https://user-images.githubusercontent.com/98370780/233218620-897698a0-12cf-4012-bff6-3cda4ae8be2b.png">

You will notice there are boxes inside of those columns with work that needs to get done.  In GitHub, these tasks are called **Issues**.  Outside of GitHub you may hear people use the term _ticket_ or even _user story_.  All of these things basically mean the same thing, it is a description of some work that needs to get done.

What the Kanban board looks like will be different on any project you work on.  For Access the Data, we have [two active kanbans](https://github.com/hackforla/access-the-data/projects?query=is%3Aopen+sort%3Aupdated-desc&type=classic), one for the Website we are building, and one for managing the project.

<img width="1326" alt="Screen Shot 2023-04-19 at 16 11 05" src="https://user-images.githubusercontent.com/98370780/233218844-8a642739-833d-4a59-bc61-91d9a92aadf6.png">

For the [Website Kanban](https://github.com/orgs/hackforla/projects/124/views/5) we have seven columns:
* Documents
* New Issue Approval
* New User Story Approval
* Prioritized Backlog
* In Progress
* Done
* Ice Box

The _Documents_ column is where we put project oriented documents and information so they are easily accessed for the team.  This includes our semester goals, resource links, and our current team.

The _New Issue Approval_ column is where new issues automatically go after being created.  We’ll talk about how to create issues in a bit.  Issues in this column need to be reviewed by a PM to see if the task is well defined enough to be worked on.  If it is, the PM needs to move the issue either to the Prioritized Backlog or the Ice Box.

The _New User Story Approval_ column is where new issues for user stories go after being created.  We’ll talk about how to create issues in a bit.  Issues in this column need to be reviewed by a PM to see if the task is well defined enough to be worked on.  If it is, the PM needs to move the issue either to the Prioritized Backlog or the Ice Box.

The _Prioritized Backlog_ is where all tasks ready to be assigned live.

When an issue has been assigned to someone, it goes into the _In Progress_ column.

When an issue has been completed, the PM will make a note at the bottom of the issue and hit the “Close” button.  This automatically moves the issue into the _Done_ column.

If an issue requires that another issue be complete before work can start, those prior issues are considered **dependencies**.  When an issue is waiting on dependencies to be complete, the issue goes into the _Ice Box_ column.

For a more in-depth information check out the (draft) [Hack for LA Kanban guide](https://docs.google.com/document/d/11Fe7mNdmPBP5bD_yLJ1C0_I1TmoK47AuHHrdhdDyWCs/edit#heading=h.ixgh0sbwabmt).

[Back to Top](#)



<br><br>
#### 1.1.2 Creating Issues
There are a couple different ways to create an issue in GitHub.  

_First way_ is through the main repo page Issues > New Issue > Blank Issue - Get Started
<img width="940" alt="Screen Shot 2023-04-19 at 16 29 53" src="https://user-images.githubusercontent.com/98370780/233221109-d7fff056-fdf8-418b-801f-d908dabcf8a9.png">

Then...

<img width="937" alt="Screen Shot 2023-04-19 at 16 30 20" src="https://user-images.githubusercontent.com/98370780/233221171-d1570f85-5184-4057-8883-c25bef6fd8e6.png">

Then...

<img width="939" alt="Screen Shot 2023-04-19 at 16 30 36" src="https://user-images.githubusercontent.com/98370780/233221208-e3fc035d-1ef5-414c-ba6d-9e1e206a229d.png">

_Second way_ is if you have an issue open already and want to open a new one, for example, if you have the agenda issue open:
<img width="938" alt="Screen Shot 2023-04-19 at 16 31 06" src="https://user-images.githubusercontent.com/98370780/233221253-d194ac30-d313-444b-a3b7-99c19a1ee3bb.png">

Once you have a new blank issue open, this is what it looks like:
<img width="940" alt="Screen Shot 2023-04-19 at 16 31 35" src="https://user-images.githubusercontent.com/98370780/233221299-2a2bbb0e-cfd2-47d2-8efc-d5d4d02974e7.png">

Creating a blank issue comes with a template for you to fill in.  It may be a good idea to take a look at other issues currently being worked on to better understand how we are writing issues. 

You’ll notice that the headings of each section start with ###.  That is because it is written in markdown.  Oh, but not just any markdown, it is a special GitHub Flavored Markdown (GFM).  If you are not familiar with any kind of coding, fear not, you will catch on quickly.  There are formatting buttons on top to help you out but here is the syntax (coding grammar) for making different sizes:
<img width="937" alt="Screen Shot 2023-04-19 at 16 31 57" src="https://user-images.githubusercontent.com/98370780/233221353-fd16d817-e0ac-4e0d-82b8-e5e4b8c42773.png">

If this seems fun and interesting to you [click here to follow the rabbit down the hole](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

Once you have given your issue a descriptive title and filled in the information on what work needs to be done, you will need to fill out the metadata of the issue.  Let’s take a closer look at the right side column of the issue:
<img width="921" alt="Screen Shot 2023-04-19 at 16 32 50" src="https://user-images.githubusercontent.com/98370780/233221462-31a51c8a-8d1e-4646-9169-084d9d9a48da.png">

<img width="668" alt="Screen Shot 2023-04-19 at 16 33 29" src="https://user-images.githubusercontent.com/98370780/233221516-223c5f65-642b-4a54-bd91-8729a0c924eb.png">

Don’t worry about milestones right now, we are not using them for the project MVP as we are still in an exploratory space.

[Back to Top](#)


<br><br>
#### 1.1.3 Closing Issues
There are two main reasons to close an issue:
* It is complete
* It is no longer work that needs to be done

When either happens, we need to close the issue.  Only repo admins and issue creators are permitted to close an issue on GitHub.  Admin access is given to PMs and leads.  At the end of every issue there is a comment box with a Close issue button and a little dropdown of close options.

<img width="876" alt="Screen Shot 2023-04-19 at 16 35 24" src="https://user-images.githubusercontent.com/98370780/233221724-130762d7-aeb3-4b57-b5ec-accfbc0f31ab.png">

If the issue is complete, leave a comment and CLOSE AS COMPLETED.

If the issue is no longer needed, leave a comment why and CLOSE AS NOT PLANNED.

[Back to Top](#)


<br><br>
#### 1.1.4 Issue Templates
There are some processes and tasks that we do a lot of, such as onboarding and offboarding.  To save ourselves the time of having to think through everything that needs to happen, we use templates for creating those issues.  Here is the path to the templates:

Issues > [New issue](https://github.com/hackforla/access-the-data/issues/new/choose)

Sometimes a process we do changes a bit and we have to update one of the templates.  Or maybe we find ourselves doing a lot of something so we want to create a new template.  Here are the steps:

_**Shortcut: [here](https://github.com/hackforla/access-the-data/issues/new?assignees=&labels=feature%3A+administrative%2C+size%3A+1+pt&template=template-issue-creation-updates.md&title=Create%2FUpdate+%5Bname%5D+issue+template) is a template that lists out all of these steps.**_

1. Locate the issue
   1. Go to settings
   1. scroll to Features > Issues
   1. Click "Set up template"

_If you are UPDATING an issue:<br>_
2. Locate the template you want to update
   1. Click "Preview and edit"
   1. Click the pen icon to edit
   1. make edits
   1. “x” out of edit mode and make sure everything looks correct
   1. Scroll up and click “Propose changes
   1. Make a note about changes that were made and click “Commit changes”


_If you are CREATING an issue:<br>_
2. Create the issue
   1. Scroll down and click “Add template: select” > “Custom template”
   1. Click “Preview and edit”
   1. Click the pen icon to edit
   1. add as much information for the template as you feel will be consistent across this common process, including what labels will always be needed
   1. “x” out of edit mode and make sure everything looks correct
   1. Scroll up and click “Propose changes
   1. Make a note about changes that were made and click “Commit changes”

[Back to Top](#)

<br><br>
### 1.2 Project Planning
   _1.2.1 [Onesheet / roadmapping](https://github.com/hackforla/access-the-data/wiki/PM-Guide#121-onesheet-/-roadmapping) <br>_
   _1.2.2 [Running retrospectives](https://github.com/hackforla/access-the-data/wiki/PM-Guide#122-running-retrospectives) <br>_
   _1.2.3 [Planning "sprints"](https://github.com/hackforla/access-the-data/wiki/PM-Guide#123-planning-"sprints") <br>_
   _1.2.4 [Updating project information](https://github.com/hackforla/access-the-data/wiki/PM-Guide#124-updating-project-information) <br>_




<br>

#### 1.2.1 Onesheet / roadmapping

A roadmap is a document that outlines, generally, when certain milestones of a project are going to be.  What this looks like will be different anywhere you go, and require regular maintenance.  However, no one is at Hack for LA full-time so we use a much more simple tool: a one sheet.  Here is the [2023 semester one AtD one sheet](https://drive.google.com/drive/u/0/folders/1vvPi-4H6GwmsyLZIRyqW9PdHtiNqpqoa) as an example.

As you can see, it includes:
* the logo
* website address (which as of writing this is our GitHub README)
* project overview
* MVP milestones (I know, I said we are not using milestones but these are very abstract)
* Six-month roadmap

This little bullet point list is our roadmap, and it outlines our plans for the semester and needs to be updated every six months.  Every January and July, we need to 
1. Update these goals in [AtD Google Drive](https://drive.google.com/drive/u/0/folders/1vvPi-4H6GwmsyLZIRyqW9PdHtiNqpqoa) 
1. Replace the old one sheet for the new one on the [Hack for LA product one master list](https://github.com/hackforla/product-management/tree/master/project-one-sheets)
1. Update the [AtD project page](https://www.hackforla.org/projects/access-the-data) by creating a [ticket for VRMS](https://www.vrms.io/login)

[Back to Top](#)



<br><br>
#### 1.2.2 Running retrospectives
The first week of each month at Hack for LA is Planning Week.  During planning week, Hack for LA does not conduct regular Community of Practice meetings, and projects do not hold their normal weekly meetings.  What we do instead is run a **retrospective**.  A retrospective is a team exercise where we evaluate how the project is going and what changes need to be made.  

A popular format for retrospectives is START, STOP, CONTINUE.  This is the format we use (but it doesn’t always have to be) and we run the exercise on a Google Jamboard.  It looks like this:

<img width="759" alt="Screen Shot 2023-04-19 at 21 30 09" src="https://user-images.githubusercontent.com/98370780/233258549-003577b7-9d2e-4fe8-b590-80f4690cded4.png">

This template can be found [here](https://jamboard.google.com/d/1QP9d60DOsMU85t0KR7pkSRlnJy3aPMKchFkr9pIgxAI/viewer?f=0).  An example of a filled-out exercise can be found [here](https://jamboard.google.com/d/1yZba6ETBPBxBMW02lp6vEgZP1x75vJfWRWUzD8jXVPQ/viewer).

The Jamboard allows everyone to edit the board at once with the tools listed on the left.  Feel free to play around with these if you are unfamiliar with Jamboard, but the only ones needed for the retrospective exercise is ‘sticky note’ and ’pen’.

_Note: We’ve tried using the Zoom whiteboard but there seems to be technical issues that pop up for different Operating System users, so we stick to Jamboard._

Before the meeting, make sure you
1. Let the team know the regular meeting will be a retrospective exercise.
1. Create a copy of the template and label it with the date of the exercise.
1. Include a link to the jamboard in the agenda.

[Here](https://github.com/hackforla/access-the-data/issues/259#issuecomment-1496694941) is an example of what the agenda for a retrospective exercise looks like.

At the meeting, you want to 
1. Briefly remind everyone what the semester goals are (from the One Sheet).
1. Send a link in the chat to the jamboard so everyone is looking at it at the same time.
1. Ask everyone to spend a few moments filling out sticky notes of thoughts they have on new things we need to try doing under START, things that are not working under STOP, and things we are doing that are working great under CONTINUE.
1. When it looks like no more stickies are being posted, invite everyone to take a moment to review what everyone wrote and to put a little tick with the pen tool on any sticky note they feel warrants further discussion.
1. When folx are done reading, go through the sticky notes that got the most ticks and discuss.
1. Take notes in the agenda on any decisions that were made in the discussion and any Action Items that may have resulted.

After the meeting be sure to save and follow-up on any notes and action items.

[Back to Top](#)


<br><br>
#### 1.2.3 Planning "sprints"
Out in the world, you have probably heard of the term “sprints” in regards to the Scrum method of project management.  Oftentimes, a sprint is a measurement of 1-4 weeks of work.  Because we are working with volunteers it is hard to maintain that level of consistency.  After all, most volunteers are working about 6 hours a week, including meetings.  So a sprint setup is not super helpful.  When people volunteer at the kitchen, they just want you to give them an apron and a ladle.  So our planning needs to be about making aprons and ladles.

Every Wednesday when we meet, we look at the current issues, discuss where we are on the project, and determine what needs to happen next.

[Back to Top](#)



<br><br>
#### 1.2.4 Updating project information
One of the most important tasks of the PM is to make sure that project information is up to date wherever it is published and well communicated.  Here is the normal maintenance plan:

One sheets (every six months)
* [Google Drive](https://drive.google.com/drive/u/0/folders/1vvPi-4H6GwmsyLZIRyqW9PdHtiNqpqoa)
* [Hack for LA product one master list](https://github.com/hackforla/product-management/tree/master/project-one-sheets)
* [AtD project page](https://www.hackforla.org/projects/access-the-data) (called the “Overview”)
   * Need to create a ticket with VRMS 
* [AtD Wiki](https://github.com/hackforla/access-the-data/wiki#read-about-our-project)

<a id="meeting-times">Meeting times</a> whenever there are changes to recurring meetings
* In the calendar (duh)
* [AtD project page](https://www.hackforla.org/projects/access-the-data)
   * Log onto https://www.vrms.io/
   * Click “Projects” at the top (it looks like a heading, not a button, I don’t know why)
   * Click “ACCESS THE DATA”
   * Scroll to the bottom and either edit a meeting or “Create new event”
_If you are having issues logging in, check out the [VRMS guide on editing meeting times](https://docs.google.com/presentation/d/1bv9QH-d5qKtFCaecgCvsv608IoeLIpHfW7cEEqijHyE/preview?slide=id.g20628192ba7_0_93)._

[Back to Top](#)

<br><br>
### 1.3 Managing Meetings
   _1.3.1 [Scheduling](https://github.com/hackforla/access-the-data/wiki/PM-Guide#131-scheduling) <br>_
   _1.3.2 [Agendas](https://github.com/hackforla/access-the-data/wiki/PM-Guide#132-agendas) <br>_
   _1.3.3 [Leading Meetings](https://github.com/hackforla/access-the-data/wiki/PM-Guide#133-leading-meetings) <br>_



<br>

#### 1.3.1 Scheduling

**Logging into [accessthedata@hackforla.org](mailto:accessthedata@hackforla.org)**

To access the calendar you will need to log into the [accessthedata@hackforla.org](mailto:accessthedata@hackforla.org) Google account.  To log in you will first need to log into [1Password](https://1password.com/) to get the credentials to log into the AtD Google account.  There, you will find the username, password, and authentication code.  All accounts at HfLA use two factor authorization and the code to get into the account changes every 30 seconds.  It looks like this:

<img width="529" alt="Screen Shot 2023-04-19 at 21 38 18" src="https://user-images.githubusercontent.com/98370780/233259562-3bda2365-1113-4595-880a-008826b80015.png">

**Scheduling a meeting**

Once you are in the account, you can go to calendar.google.com to view the calendar.  Just click on the day you want to create a meeting for and edit the details of time, link to agenda if there is one, and who the invitees are.  For one-off meetings it is totally ok to use a Google Meet room.

**PLEASE AVOID SCHEDULING FULL-BLOCK MEETINGS.  That is to say, please schedule 50 minute meetings instead of 1 hour meetings, and 25 minute meetings instead of 30 minutes. People need breathing room between meetings and we strive to have a culture of respecting others’ time on this project.**

**Scheduling recurring meetings**

Recurring meetings are a bit more involved, so I will list out steps for this:
1. Poll the team to see what the best suitable time is for this new recurring meeting
1. Schedule in Zoom:
   1. Check the [Zoom assignment spreadsheet](https://docs.google.com/spreadsheets/d/15P3MYyNQ7Xn0pqdrTynDDipjrLl5LCN9xHVLhk9SWa8/edit#gid=1276874845) to see which room is available for that time (some times may be very difficult to find)
   1. Update the spreadsheet with the new recurring meeting information
   1. Log into that [Zoom account](https://zoom.us/) (you may need to access that Zoom rooms Google account with information on 1Password)
   1. Click Meetings > + Schedule a Meeting
   1. Fill in topic as “AtD - [name of team/function, ie Research]”
   1. Fill in
      1. When
      1. Duration
      1. Check box for ‘Recurring’ and fill in those details
   1. Save
   1. Scroll to the bottom and click “Copy Invitation”, and then copy from “Join Zoom Meeting” down
1. Create calendar entry and invites
   1. Log into [accessthedata@hackforla.org](mailto:accessthedata@hackforla.org) Google account and go to calendar.google.com
   1. Schedule a meeting as described above in the previous section, but click the dropdown arrow where it says “does not repeat” and update it to say what cadence you need
   1. Paste the Zoom info in the description below whatever other meeting notes you might have
   1. [side-note] For extra points, save the meeting BEFORE adding anyone to the invite.  Go through the rest of the year and remove any of the meetings that overlap with scheduled holidays and days off.  This way, you won’t have to cancel meetings, they will already not be on the calendar.
   1. Then add invitees and send
1. Update the cadence information as described [above](#meeting-times)

[Back to Top](#)


<br><br>
#### 1.3.2 Agendas
All agendas are kept as issues on GitHub on the AtD Project Management Kanban.  Navigation is GitHub > Projects > ATD Project Management > On-Going items.  You can look at either the [PM](https://github.com/hackforla/access-the-data/issues/258) or [All Team](https://github.com/hackforla/access-the-data/issues/259) agendas to see how agendas are structured.  If there is a meeting with the whole team, it gets put under onto the All Team agenda, be it a retrospective or demo day or regular weekly meeting.

Please look to these as templates if you need to start another agenda issue.  A new issue should be made if it is a meeting for a different team or if it is a new year.  At the beginning of the year it is a good idea to start a new issue for the team meetings as they can get quite lengthy.

Some good hygiene tips for creating agenda issues is to add an “agenda” label and to add a link at the top of the issue to the most recent agenda.

[Back to Top](#)


<br><br>
#### 1.3.3 Leading Meetings
Leading meetings can be intimidating at first, but if you plan well enough and foster good collaboration you'll be confident and running meetings like a champ in no time!

Here are some tips:
- Be prepared - make sure there is an agenda ready and that all expectations have been communicated to the team via email invite and agenda issue.
- Remind the team on Slack of the meeting a few minutes before and share a link to the Zoom room.
- Make sure everyone has an opportunity to participate.  If there is a discussion and someone has been largely quiet, ask them what their opinion on the matter is.
- Make sure one topic isn't dwelled on for too long, everyone has issues they are working on.  If a topic seems important enough to spend significant time on, suggest to the team that a separate meeting be scheduled to address it.
- TRY TO KEEP TO 50 MINUTES OR LESS.  A lot of meetings get put back-to-back and people appreciate it when they can breathe a little between.

[Back to Top](#)



<br><br>
### 1.4 Managing the Team
   _1.4.1 [Onboarding/offboarding](https://github.com/hackforla/access-the-data/wiki/PM-Guide#141-onboarding/offboarding) <br>_
   _1.4.2 [Posting open roles](https://github.com/hackforla/access-the-data/wiki/PM-Guide#142-posting-open-roles) <br>_




<br>

#### 1.4.1 Onboarding/offboarding
Even though there is a process for getting people onboarded onto Hack for LA, we still need to onboard them to the project as well.  This process can be time consuming, so be sure that when someone shows an interest that you talk to them beforehand to see if it is worth the time and effort to go through this process with them.  It's frustrating when you onboard someone and they never show up to meetings.  So get some face time in with them first and ask:

- What kind of time commitments can you make to this project?
- How long do you intend to volunteer for?
- Why are you interested in THIS project in particular?

To help move this process along more swiftly here are some issue templates for onboarding and offboarding people.

[Onbaord PM](https://github.com/hackforla/access-the-data/issues/new?assignees=&labels=documentation%2C+feature%3A+administrative%2C+role%3A+project+management%2C+size%3A+1+pt&template=onboard-pm.md&title=Onboard+%5Bname+of+new+PM%5D)
 | [Onboard Developer](https://github.com/hackforla/access-the-data/issues/new?assignees=&labels=feature%3A+administrative%2C+role%3A+project+management%2C+size%3A+1+pt&template=onboard-developer.md&title=Onboard+%5BDeveloper+name%5D)
 | [Onboard UX/UI](https://github.com/hackforla/access-the-data/issues/new?assignees=&labels=feature%3A+administrative%2C+role%3A+project+management%2C+size%3A+1+pt&template=onboard-ux-ui.md&title=Onboard+%5Bnew+UX%2FUI+volunteer+name%5D)

[Offboard PM](https://github.com/hackforla/access-the-data/issues/new?assignees=&labels=feature%3A+administrative%2C+role%3A+project+management%2C+size%3A+1+pt&template=offboard-pm.md&title=Offboard+%5BPM+name%5D)
 | [Offboard Developer](https://github.com/hackforla/access-the-data/issues/new?assignees=&labels=feature%3A+administrative%2C+role%3A+project+management%2C+size%3A+1+pt&template=offboard-developer.md&title=Offboard+%5BDeveloper+name%5D)
 | [Offboard UX/UI](https://github.com/hackforla/access-the-data/issues/new?assignees=&labels=feature%3A+administrative%2C+role%3A+project+management%2C+size%3A+1+pt&template=offboard-ux-ui.md&title=Offboard+%5BUX%2FUI+name%5D)

[Back to Top](#)


<br><br>
#### 1.4.2 Posting open roles
_A issue template for posting open roles can be found [HERE](https://github.com/hackforla/access-the-data/issues/new?assignees=&labels=feature%3A+administrative%2C+role%3A+project+management%2C+size%3A+1+pt&template=recruit---post-for-new-volunteer.md&title=Recruit+new+%5BROLE%5D)._<br>

There are two places we post open roles for Access the Data:
1. The [Open Roles wiki](https://github.com/hackforla/access-the-data/wiki/Open-Roles)
1. The Community of Practice open roles boards 

To create a posting in the AtD Open Roles wiki, navigate to the [wiki](https://github.com/hackforla/access-the-data/wiki/Open-Roles) and click the `edit` button.  Use this example for what needs to be in there:<br>
<p align="center">
<img width="732" alt="Screen Shot 2023-05-08 at 14 53 43" src="https://user-images.githubusercontent.com/98370780/236945867-acd401ad-42e8-4b80-97cf-d1a44db9a542.png">
</p>

Next you will want to post on Open Role card on the Community of Practice board.  The project volunteers come from the various Hack for LA Communities of Practice.  Find to the appropriate Community of Practice GitHub repo, navigate to their project boards, and go into their Open Roles board.  Here is a shortcut to all of the open roles boards:<br><br>
_[UX/UI Design](https://github.com/orgs/hackforla/projects/67/views/4)_ <br>
_[UX/UI Research](https://github.com/orgs/hackforla/projects/67/views/8)_ <br>
_[UX/UI Writing](https://github.com/orgs/hackforla/projects/67/views/9)_ <br>
_[Product Management](https://github.com/orgs/hackforla/projects/67/views/5)_ <br>
_[Ops](https://github.com/orgs/hackforla/projects/67/views/7)_ <br>
_[Marketing](https://github.com/orgs/hackforla/projects/67/views/10)_ <br>
_[Data Science](https://github.com/orgs/hackforla/projects/67/views/6)_ <br>
_[Engineering](https://github.com/orgs/hackforla/projects/67/views/3)_ <br>

You will notice that in each project board, there is a column made out for specific roles with a description of that role.  As a shortcut to making a new position, you can navigate to the "Filled" column and look for a previous Access the Data posting, such as [this one](https://github.com/hackforla/product-management/projects/8#card-76483249).  But to create a brand new position:

1. Navigate to the appropriate open roles board and column
2. Click the + sign to create a new card
3. Add this line to include our logo: ``<img src="https://user-images.githubusercontent.com/10827101/169327862-09c89c93-c002-4436-a6f6-9ded150c3393.jpg" />``
4. Then fill in this information:


```
**Project Name:** Access the Data

**About the Project**: Access the Data is on an exploratory mission to build a platform for municipalities to make open government data accessible. 

**Volunteer Opportunity:** We are looking for a [ROLE NEEDED] to join Access the Data to help [DESCRIPTION OF WORK NEEDED].

**Duration:** [EITHER SAY 'Open ended' OR WHAT YOU EXPECT THE DURATION NEEDED FOR THE WORK0.

**Who to communicate your interest to:**
- Slack channel link: [#access-the-data](https://hackforla.slack.com/archives/C01L2ANCG6M)
- Slack name of person to contact in the channel: [THE CURRENT PROJECT/PRODUCT MANAGER]

**When we meet:**
Team Meeting: Wednesdays 5-6PM PST
[IF THERE IS A SUB-TEAM FOR THIS ROLE, PUT THAT MEETING INFO HERE]

[Read more about the project](https://www.hackforla.org/projects/access-the-data)
```

A further step you can take is to go onto Community of Practice (CoP) channels for whichever role you need and ask if anyone there is looking for a volunteer opportunity.  The community leads may even be able to direct you to someone they know is not working on a project.

When you get a 'bite' meet up with the potential volunteer to
- Give them some background on the project
- Make sure they are capable of the work needed
- See if they can commit to at least 6 hours a week
- See if they can commit to at least 6 month on the project or to the end of project if it will be less than 6 months.

If it's a good match, start up an onboarding issue and give them a tour of the project board.  Some roles may require that they just observe meetings for a couple of weeks before they start making contributions.

If you have gotten to this far in the process and are feeling confident about your new recruit, got back to the open positions board and move your recruitment card from the role column to the 'filled' column.

[Back to Top](#)

<br><br><br>
## 2. TEAM LAYOUT
This is how the Access the Data team is structured.  This diagram is what the team looks like when we are “scaled up” with a larger team.  As of writing this, we only have one person serving each function, so there is no one working under a lead.

<img width="1044" alt="Screen Shot 2023-04-19 at 21 55 31" src="https://user-images.githubusercontent.com/98370780/233262035-21e31eb1-f5bb-4bfa-a51c-41055cfa24c6.png">

[Back to Top](#)


<br><br><br>
## 3. TOOLS
Project Management:
* GitHub
* 1 Password

Communications:
* Slack
* Google Meet

Documentation:
* Google Drive
* GitHub Wiki

Meetings:
* Zoom
* Google Jamboard

Design:
* Figma

[Back to Top](#)


<br><br><br>
## 4. RESOURCES
* [PM Community of Practice](https://github.com/hackforla/product-management)
* [Guides Tracker](https://github.com/hackforla/product-management/issues/128)
* [Onesheet Tracker](https://github.com/hackforla/product-management/issues/3)
* [Glossary](https://docs.google.com/document/d/1wYw4B7-RaY5wkGCJr9HijUP1b6pEUZO2_qbXF8Bj6DE/edit?usp=sharing)
* [GitHub Flavored Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
* [How to update Issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)
* EXAMPLE TEMPLATE: [Research Roadmap](https://docs.google.com/document/d/1ywAYj0NMXQy53kVuEOmtVUdvGy51HqT67xak0EJrFXE)
* [Product Roadmap guide](https://docs.google.com/document/d/1sZHHfqXoui4zsMQ2l_O3TRIJcXQnyOO-bF-KY9jl4qM)
* [Project Charter](https://docs.google.com/document/d/1hAxvBz3edPBLRFM23r7GSfX8GR11V6yJqyp7kieFczY/edit?resourcekey=0-MYHK7mTS8WoWNJJCfDcwQw)

[Back to Top](#)