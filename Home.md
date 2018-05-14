Welcome to the development-processes wiki!

Information can go on this main page until it becomes developed enough to become its own page. Hopefully that will result in an organic growth of this wiki in a way that makes sense for users/viewers.

<b>TODO</b>: Some things that have yet to be written:
<ul>
    <li>design practices (get people to use the app in-person, observe their behavior, see what they like, don't like, where they have difficulties, and ask them questions)</li>
    <li>QA practices (e.g. automated QA)</li>
</ul>

<h3>Where do tickets come from (in a commercial setting)?</h3>
<ul>
    <li>Stakeholders (a lot of the time, this feedback will be higher-level, e.g. regarding the direction of the entire company/business, rather than asking for a feature on an app - unless the stakeholders are your users)</li>
    <li>Upper management - someone who reports to upper management should be watching/analyzing user usage data (e.g. how many people get to which sections of the website/app) and reporting back to management, and management should either conceptualize improvements, consult someone regarding how to make improvements, or delegate the responsibility to someone to figure out how to make improvements (e.g. UX expert). Make decisions and prioritization of high-level tasks.</li>
    <li>Management - this is one of the main functions of management: receive feedback/inputs from upper management, developers, QA, users, and support, and then be able to prioritize mid- to low- level tasks to meet high-level priorities. Sometimes a low-level issue can increase in severity (e.g. accidentally losing user data), which would feed back to upper management and likely become first priority.</li>
    <li>Users (usually through support calls/emails/live chats/feedback forms/customer surveys)</li>
    <li>Developers (e.g. finding bugs in their own code or in a colleague's code)</li>
    <li>In a commercial setting, tickets are usually created by managers and customer support. By limiting who creates tickets, there's a better chance to reduce duplicates. That's not always possible in a public setting like GitHub, and people should feel encouraged to contribute, so anyone should make tickets on github, especially for reporting issues. Feature requests, if there are few enough for a repository/project, the FRs should be contained within a single ticket and have all of the FRs be managed by one person at the top of the ticket in the first message. That will make it easier for first-timers to see that there's a centralized place for all the FRs.
</li>
</ul>

<h3>Types of tickets</h3>
<ul>
    <li>Features</li>
    <li>Design/redesign</li>
    <li>Fixes
        <ul>
            <li>Bug fixes (it's behaving incorrectly). "...[S]ecure software must do what it's supposed to do <i>and nothing more</i>." (Mark Stamp, Information Security: Principles and Practice)</li>
            <li>UX fixes
                <ul>
                    <li>e.g. "no one even realized that button/feature was there" (note that this is why companies collect data on usage statistics regarding what features people use - you can't know that people don't use a feature if you don't know what features people do and do not use. if your only metric of success is the number of orders you receive, you probably don't have enough to do your best)</li>
                    <li>e.g. "people don't know what to do at this step" (in analyzing usage data, this looks like a drop-off, or at least showing that people don't make it to the next step)</li>
                </ul>
            </li>
        </ul>
    </li>
</ul>

<h2>Ticket Priorities</h2>
<ol>
    <li><b>Immediate</b>: These should be completed before working on any other tickets. Until this is fixed, users can't use this, or otherwise leaving it unfixed could tarnish reputation (think of a hospital patient whose severity of permanent damage increases as time passes while this isn't dealt with)</li>
    <li><b>Urgent</b>: Should be worked on before high-priority tickets. These could include bugs that can cause long-term damage if not fixed now</li>
    <li><b>High</b>: Elevated above normal tickets and should be completed before working on normal-priority tickets.</li>
    <li><b>Normal</b>: Default status of a ticket when that ticket doesn't need to be completed any sooner than any other ticket.</li>
    <li><b>Low</b>: Why does this ticket exist? Maybe it could become more important in the future?</li>
</ol>

<h2>Ticket Status (Development/Ticket Lifecycle)</h2>

<ol>
    <li><b>New</b>: isn't being worked on right now, but will be when all other higher-priority and in-progress tickets with the same priority are done.</li>
    <li><b>In-progress</b>: It's being worked on right now. Ideally, each developer should only have one in-progress ticket at a time. There may be exceptions. The developer will either:
        <ul>
            <li>Complete work on this ticket and mark the ticket as "Completed" and assign to their manager, or:</li>
            <li>Determine that the ticket doesn't include enough information (ambiguities or omissions) to complete this ticket. Depending on the situation (that will require a judgement call, and depending on the situation you may be able to immediately speak directly to your manager, but this will be different in organizations with developers around the world in different time zones), the developer can either do some work on the ticket before asking for feedback, or simply ask for feedback before doing any work. When a ticket is in feedback mode, the ticket should ideally be assigned to the manager (e.g. not necessarily to the UI person who did work on a design-related ticket who unintentionally introduced the ambiguity/omission) - that way the manager can keep track regarding the status of their developers.</li>
        </ul>
    </li>
    <li><b>Feedback</b>: This ticket can't be worked on any more until feedback is provided. The ticket may have an ambiguity, an omission, or require a decision that the developer feels it is not in their own authority to make. If the feedback required is really small, the developer could speak directly to the person feedback is needed from, eliminating the need to use the "Feedback" status and delay development, but if the feedback required is more detailed, e.g. regarding different possibilities for implementing that require making a decision, then the ticket should be assigned to their manager.</li>
    <li><b>Completed</b>: a developer has done all the work described in a ticket, done at least preliminary QA on their own work, and now assigned it to their manager under the "Completed" status. The manager would then review the work and, if it's a coding-related ticket, probably assign it to QA with the "QA" status.</li>
    <li><b>QA</b>: It's been assigned for Quality Assurance review. The person who does QA should be a different person than the developer who did the work on the ticket, for the same reason that messy UIs usually result when the only user of a piece of software is the developer (i.e. when a developer of a particular software knows that they themselves are the only person who will ever use that software, instead of making the UI user-friendly, they are more likely to learn how to deal with the user-unfriendliness.) It should be checked that it follows the expected behavior, doesn't exhibit any new strange/bad behavior, and that other things that are related to the affected code still work as expected. After completion of QA work, the ticket should be assigned with "Completed QA" status, usually back to the same manager as before (regardless of the outcome of the QA - positive or negative).</li>
    <li><b>Completed QA</b>: The relevant code has been tested by QA, and that person has written a designation that the behavior is as intended, or a list of one or more issues they found. If there are issues, the manager can assign back to the developer, or if it's working, the manager can now either do their own additional QA, or decide that it's behaving properly and merge into master/production or wherever it belongs at the moment (depending on the specific processes in use of the organization)</li>
    <li><b>Closed</b>: All development/QA on this is complete and the code has been merged in. Tickets in this category shouldn't show up in the default ticket searches/filters/views anymore unless someone is searching all/closed tickets.</li>
</ol>




<h3>Commit/pull/merge master/push practices</h3>

This series of commands should be your muscle memory:
<pre>
# commit: add a HELPFUL message, so you and other people
# can search commit messages later and see what was
# really done - you shouldn't have to read the code
# changes to know what was done in a commit.
git commit

# pull: get the newest master
git pull

# merge master into your branch: handle
# merge conflicts while it's still easy
# and straightforward
git merge master

# push, so other people can review your work,
# or if your computer explodes/melts/runs
# away, you won't lose your work
git push
</pre>

<h4>When to commit/pull/merge master/push:</h4>
<ul>
    <li>When finishing implementation of a feature.</li>
    <li>At points of time while implementing a feature, when the code is working.</li>
    <li>At least twice per day, even if the code isn't working: in the middle of the day, and at the end of the day. If the code isn't working, begin the commit message with "WIP" (work-in-progress, indicating that the code isn't working or the ticket it corresponds to isn't complete in this commit).</li>
</ul>


<h4>Why commit/pull/merge master/push so often:</h4>
<ul>
    <li>You should merge master into your code as soon as you create a commit, otherwise you're increasing the likelihood and scope of merge conflicts.</li>
    <li>That way, if there are any merge conflicts, it should only take 5-30 minutes instead of a whole day (at the startup I worked at, before this practice was added to our development process, one of the developers had not merged master into his branch in the few days while he was working on his branch/ticket, and when he finally did try to merge master into his branch, it took him at least half a day to handle merge conflicts.)</li>
</ul>



<h3>Branches</h3>
Usually, in a University class project, branches shouldn't be used unless the project becomes substantial. Some people may feel that a branch is a way to go, but branches should only be used if there are one or more managers who are managing the merging of branches into master/production (also, the manager and developer should be different people, not one and the same person).

Consider these situations:
<ul>
    <li>Before having some experience with branches in a team environment, you may think that branches will help prevent merge conflicts as a result of everyone not working on the same branch... that's not the case. Instead, now instead of just handling merge conflicts from 2-3 commits, now you have to handle merge conflicts from multiple commits on multiple branches.</li>
    <li>Small-scale experiments for proof-of-concept. Instead, have a subdirectory devoted to these. Keep the experiment self-contained but on the main branch so that it can be reviewed in the future. (If security is a concern, then it may be better to have a separate repository for code samples of this sort.) One downside of creating a branch: in a University class setting, my classmate put his work on a branch on his local computer so he could test a proof-of-concept, but then never pushed the branch, and deleted it on his local machine (he never got the related code working on the main project; I ultimately fixed it, so instead of being able to claim the majority of the credit for the work he would done with proof [which he had deleted], the git logs showed that I had done a big chunk of the work on that feature.)</li>
</ul>
