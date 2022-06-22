How to be a good programmer/How to be a good software engineer

## Be a human (or pretend to be)

* Put yourself in their shoes and try to emphasize with people. Try to consider questions and comments as if the person asking has the best intentions. This is often hard and will require conscious effort, particularly when you’re working with a team that has frequent disagreements with you.
* People are submitting their best effort and ideas in their code reviews/designs. Be as kind as you can in your feedback while giving corrections.
* Remember, if people are afraid to ask you questions and do not come to you for advice/help, then you aren’t as effective as you could be.

## Ask questions

* Being a good dev isn’t about knowing everything. Often, being a good dev means asking the right questions. Or sometimes even the wrong questions because they get someone else thinking about something.
There are so many times people ask questions and I’m glad they asked it but I didn’t even know that I wanted to know the answer to that question.
* Asking questions doesn’t mean that you’re dumb!
* Asking questions means that you’re paying attention enough to be able to try and clarify things.
* https://jvns.ca/blog/good-questions/

## Answer questions

* Assume good intent and try to be genuinely helpful even if someone is asking you something that's written down. Perhaps the way you wrote something isn't clear, or maybe they just missed it while reading.
* https://jvns.ca/blog/answer-questions-well/

## Write it down

* When you’re designing a service, put it in a wiki. It serves as a reference for future devs and gives other devs ideas on what you’re working on. I routinely reference old designs to understand how things work. I also recently found a wiki by another team that is solving a similar problem as us, and pointed our team at their wikis so that we can either leverage their solution or learn from what they did.
* If you upload the .xml along with the .png while using drawio, then it’s easy to edit your diagrams. If you do nothing else from this document, do this (see attachments).
When you’re on a project, put questions/notes/comments/research into SIMs, put correspondence in tickets, email clarifications/requests, etc.
* The purpose here isn’t CYA, but to have a record of agreements/requests/questions/clarifications so that in a few months someone asks “why didn’t you do it this way”, you can say we thought about it, here’s the notes, but decided to not do it because that was would have taken 3 extra weeks.
* When you have a bug fix, copy the error into a wiki and paste the solution with it so that other people can benefit from your work.
* I’ve had a number of people send me a chime to ask clarifications on my wikis, and have had my wikis included in random code comments.
* Writing things down also makes your life easier in the future, when you’re trying to come up with a promo doc and show impact. If you get the impact around when the project launches, then you can get your PM/manager to pull the numbers. If you try to get this information 6 months after the fact, no one will help you, because they’ve moved on to the next big thing.
This is needed for your work summary for promos and for the OLRs. Having this information readily available helps your manager to help you.

## Meetings

* Have an agenda. This is really important for those meetings where you're wondering why you're there and 100% of the people are typing on their laptop not paying attention.
* After a meeting, send out meeting notes with summary/highlights/unanswered questions/action items. Some people also include a note on who attended the meeting.
* Meeting notes serve multiple functions. They allow you to summarize the agenda, inform people who weren't in the meeting, highlight agreements that were made, and if there are any disagreements with your meeting notes, allow participants to immediately clarify/correct perceptions.
* Recording and assigning action items after a meeting are important to make sure that everyone is on the same page as to what the next steps are. Someone may have made an offhand comment that you immediately forgot about, but they're expecting immediate action on.
When someone asks you a question in a meeting and you don’t know the answer, write down the question. After the meeting, send out an email to attendees with the question and answer.

## Code Reviews

* When you don’t want something done a certain way, include a suggestion on how you want it done.

* Don’t: say “Don’t name this DeliveryNannyOrder”.
* Do: say say “If we're intending to use the DNO as the Order object for ARPOA, is there a name we could use that would indicate a larger scope? If we use it for OrderNanny or anywhere else in ARPOA, DeliveryNannyOrder will end up being a misnomer. Maybe something like AuditServiceOrder?”
* If your CR is especially long/brutal, talk over the changes in person and keep in mind “Be a human (or pretend to be)”.
* If you see a lot of formatter changes, tell them to run a formatter and then resend it so that you don’t make 500 formatting comments.
* Note: You should have a formatter standard if you’re doing this. We use the default intellij settings because we’re lazy and not super nit picky, but check with your team.

## Accountability – Ownership

* Honor your commitments. Write down what you agreed to do and communicate a timeline.
* If you can’t follow through, send a follow-up email so that stakeholders know the status and that you are still going to own the resolution of it even if you aren’t the one who will actually do that thing.
We make a lot of side deals to get things done. Be the person who people trust to follow through.
* Don't commit to things you aren't in a position to commit to. eg if something takes a day, you can likely safely commit to that if that's how you get something done by another team. If it's going to take a week or more, you need to talk with your manager first.
* Don’t over-commit: Good ownership isn’t saying yes to everything. You have sprint deliverables. Do those. We usually have some flex in our schedules to take on a little bit of work, but we almost never can take on random full extra tasks.
* If something gets added to the sprint board, something else has to come off. Work with your manager to make sure this actually happens.

## Set boundaries

* There are more things to do than you have time for. Accept it. Prioritize the things that must be done.
* Your sprint deliverables need to be prioritized over a side refactor that would be nice to do but isn’t critical/writing a random doc for new hires.
* Work 8-9 hours a day and not more.
This is easier said than done, I know. But if you try to work 60 hours a week + weekends constantly, you’ll burn out and replacing you is difficult. We want you to succeed and last a while here.
That said... crunch time is crunch time. Do what you have to do. But when you’re out of crunch time, work 40 hours a week.

## Don't take it personally

* You are not your code. It's really hard to disassociate yourself from things when you get a particularly long code review where it seems like you can't do anything right (and I've had more than a few of those), but try.
* We disagree rather vigorously and expect you to defend your ideas. Your peers aren't challenging you to make you feel bad, they're challenging your ideas to make sure you've thought of everything and have come up with a solid design that can withstand criticism and you can back things up with data.
* Keep in mind that when we ask you something, that doesn't mean immediately change things. We want to make sure you've thought of something, but it might be actually be a good idea. We want you to understand *why* it's not a good idea.

## How to be a programmer

* https://github.com/braydie/HowToBeAProgrammer/tree/master/en