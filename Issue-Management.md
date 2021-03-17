
At SGB we use the [issues](https://github.com/spicygreenbook/greenbook-app/issues) page on GitHub to keep track of all open issues. To make it easier for everyone involved to easily and quickly see what the status is of each issue, we've implemented 4 different issue-types, and a number of issue-labels, which will all be explained below. Please read this page carefully, so we can all work as effective and efficient as possible.

# Type
To make it clear to anyone what type of issue it is, we use Type labels. We distinguish the following different types of issues. Each issue can/must have ONLY ONE Type label of “Bug”, “Enhancement”, “Maintenance” or “Question”. Besides this one mandatory Type label, the “Director of Technology” (optionally delegating this task to a small number of appointed Lead Developers) can assign the optional Type label of “Good First Issue” to issues that might be good for new developers to start contributing to SGB.

## Bug
Create a ‘Bug’ issue when something that was working in production, is suddenly not working anymore or showing incorrect behavior. Only things that used to work in production, and need to be fixed to work as they used to, qualify for the issue type of “Bug”.
Examples:
* An interactive map not being interactive/clickable anymore
* An image/video not being displayed anymore
* The site is ‘down’ and no longer publicly accessible
* A link is no longer working (i.e. press-kit PDF link doesn’t work anymore)

## Enhancement
Create an “Enhancement” issue when you want to request a new feature to be added, an existing feature to be changed (i.e. different design or work in a different way or order). Anything that requires a change to existing/current functionality is an enhancement.

Examples:
* Adding/Replacing/Removing a (new) feature/section/element/button
* Changing the order of elements/sections on a page
* Adding/Replacing/Removing an image or link
* Changing a navigation/menu text label
* Adding/Replacing/Removing a page
* New 3rd-party integration (such as MailChimp, CRM, social media)
* Adding/updating/removing a Sponsor or Volunteer

## Maintenance
Create a “Maintenance” issue when there is a technical need to make any updates/changes to the code base. 

Examples:
* Routine maintenance to servers/services/infrastructure
* Upgrading packages
* Moving to a new web-hosting party
* Running manual cron-jobs on a server
* Backup and restore jobs that require human involvement

## Question
Create a “Question” issue when you’re only looking to get input/feedback/answers from the developers  to fulfill an information need on the business end. Obviously, information gathered through this process could lead to the creation of a new issue of the Bug or Enhancement type down the road, but does not require any changes to the code base at this time and/or part of this issue.


# Priority
To make it more clear to developers (or volunteers in general) which issues have a higher business value/impact and which issues should be worked on first, we use the following priority levels. To make sure people don’t spend their time on issues that have become outdated/irrelevant, it will be the product/business owner’s responsibility to review all open issues at least once per month and close any issues that are not valid/desired anymore and change the priority level (up or down) when necessary.

## Low
Issues will be set to “Priority: Low” if the issue is not essential for the websites correct functioning and is more of a ‘nice-to-have’ at some point in time. 
Examples:
* An enhancement or bug that has no urgency to be deployed
* An enhancement or bug that will only be used by a very small percentage of the visitors/users, and as a result adds very little business value.

## Medium
Issues will be set to “Priority: Medium” by default. These are issues that add business value (either by adding a new enhancement or solving a bug) and should be completed sooner than later, but where the website and business would operate fine without them as well. 

## High
Issues will be set to “Priority: High” if the issue needs to be completed before a certain deadline, either because it adds high business value or needs to be completed and deployed before a certain date.
Examples:
* An enhancement (i.e. a new page/component/feature) that needs to be deployed before the start-date of a marketing campaign.
* An enhancement that will lead to many more sign-ups by new listings or volunteers
* A bug that will significantly improve user experience and is currently truly disrupting use of the website and/or breaking proper functioning of certain key features/interactions.

## Critical
Issues will be set to “Priority: Critical” only if the issue is breaking the websites correct functioning in the production environment, making it impossible for visitors/users to access the website, and it is of the utmost importance to fix the issues ASAP.
Examples:
* Visitors/Users cannot access the website/app, because the server is down
* A key feature of the website with high business value is not working at all or missing

# Status
To make it more clear to developers (or volunteers in general) what the current status is of issues, each issue will be assigned a status label. To make sure people don’t spend their time on issues that have become stale or are incomplete, the “Director of Technology” (optionally delegating this task to a small number of appointed Lead Developers) should review all newly created issues (as they come in or at least once per day) and make sure they are appropriately labeled, asking for additional information if needed and assigning them back to respective user. At least once per week the set of open issues should be reviewed for progress and relevance (issues might get outdated due to newer feature requests/designs, and close any issues that are not valid/desired anymore as well as change the priority level (up or down) when necessary.

## Abandoned
Issues that are invalid, cannot be reproduced, or simply can’t be resolved will me marked as “Abandoned”. This basically means the issue can’t or won’t be fixed and will not be worked on.

## Available
Issues with status “Available” are ready/available to be worked on by any developer. If you’re a new member of the development team, depending on your experience and familiarity with the SGB code-base, you might want to start with an issue that has the “Type: Good First Issue” label as well.

## Blocked
When an issue has the status “Blocked” it means another problem is blocking it’s resolution. Examples of other issues blocking this issue are:
* There is another issue (which should be linked to this issue) that is causing an error that could be causing this error as well.
* There is another issue (which should be linked to this issue) that requires a change in the exact same piece of code, where the other issue has a higher priority and it makes more sense to await completion of that issue before working on this issue.
* 3rd party system failure that needs to be resolved by 3rd party

## Completed
All work on this issue has been completed. This means the issue has been successfully resolved and deployed and is considered ‘closed’.

## In Progress
This issue has been picked up, and is being actively worked on at the moment, by the assignee.

## More Info Needed
The issue does not contain enough information (either in word or in design) to be worked on and needs additional information for a complete and correct understanding of the issue and/or result to be worked on.

## Review Needed
The assignee that has worked on the issue is requesting another team member to review the delivered resolution before deploying it to production.

## Revision Needed
The reviewing team member has rejected the solution and provides detailed information on what (code) revisions are needed.
