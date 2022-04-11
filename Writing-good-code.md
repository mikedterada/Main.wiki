# WritingGoodCode

# Before writing the code

Have the requirements been finalized?

Has a design been done?

Unit tests (at least sanity tests)

What are changes are you making? Write them out and think about how your changes will work in the system. Does it make sense?

Don't just start coding shit

# While writing code

Linter

Formatter

Code analysis tools

Boy scout rule - leave the code better than you found it

Keep functions small and reusable, but be careful here. DRY is often misused. YAGNI (You ain't gonna need it) and [rule of three](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming)) are important concepts. Don't over generify your code because you'll start coupling things together that shouldn't be joined together.

# After writing code

Code review or peer programming

Manual QA?

# Pre Deployment

Integration tests

# During deployment

Frequent, small deployments (Full CD preferable)

Bake time

Alarms/Monitors

# Post deployment

Dashboard

Access to additional metrics

Queryable data

# Basic guidelines

Your hack is going to become a permenant part of the code.

# Culture of quality

Deadlines can be given by leadership, but how long each thing will take should be estimated by devs. If leadership wants to provide a deadline, they can also provide additional headcount or accept a hit to scope/quality.

Your team can sacrifices testing and quality for new features but you will pay the price at some point. If you plan to stay, make plans to pay it down. If you're launching a product, getting that promo then leaving, then shovel as much shit in as you can then leave before people realize how terrible your design and code actually was.

# Best practice resources

Avoid rewriting the whole thing
https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/

Basic things
https://www.joelonsoftware.com/2000/08/09/the-joel-test-12-steps-to-better-code/

Sometimes you just need to ship shit
https://www.joelonsoftware.com/2009/09/23/the-duct-tape-programmer/

Architecture Astronauts
https://www.joelonsoftware.com/2001/04/21/dont-let-architecture-astronauts-scare-you/

The bug has to be worth fixing
https://www.joelonsoftware.com/2001/07/31/hard-assed-bug-fixin/

Avoid task switching
https://www.joelonsoftware.com/2001/02/12/human-task-switches-considered-harmful/
