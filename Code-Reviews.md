https://news.ycombinator.com/item?id=20890682

https://news.ycombinator.com/item?id=19328016

[Paypal](https://medium.com/paypal-engineering/effective-code-reviews-53d62a203b2f)

[Redhat, review code you don't really like](https://developers.redhat.com/blog/2019/07/08/10-tips-for-reviewing-code-you-dont-like/)

https://testing.googleblog.com/2017/06/code-health-too-many-comments-on-your.html

https://kickstarter.engineering/a-guide-to-mindful-communication-in-code-reviews-48aab5282e5e

https://www.ibm.com/developerworks/rational/library/11-proven-practices-for-peer-review/

https://kevin.burke.dev/kevin/the-best-ways-to-find-bugs-in-your-code/

Read your code review over before submitting it. Make changes then rebase. I'll often find small things to fix. Sometimes I'll find large things to fix.
Make the change as small as possible while still having it make sense/be testable.
If there are multiple teams involved, have your team review it before sending it to your partner team.
Go through a mental checklist of things to check for:
Do you clearly explain WHY you're making this change?
Did you run your formatter?
Do the names of things make sense?
Do you have unit tests?
Do you have integration tests?
Did you document your manual testing?
Are there new alarms/metrics required?
Here's the commit template we use

The biggest thing is when you get comments about things, don't repeat those same things over and over. We ALL get comments on what can be improved, and yes, we all sometimes get lazy.

Disassociate yourself from your code (it's very hard!), especially when you get a CR that has a million comments. This will be easier with time when you find a piece of code and you're like who wrote this!, then you look, and it was you when you were new.