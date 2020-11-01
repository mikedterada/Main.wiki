# Process for creating a design doc

This is documenting my workflow while doing a system design. It isn't intended to be a "you must do this", but rather, "this is how I do it, hopefully some of this can help you".

## First, Identify the problem

I learn more about the problem first by talking with whatever SMEs we have, or by researching online. I document my findings and will discuss it with my team/pm/manager. Usually there is a lot of clarification about requirements here because I don't want to scope/design something different from what is actually desired. I try to be very careful about the xy problem (https://en.wikipedia.org/wiki/XY_problem) because sometimes people will tell me the solution they've envisioned instead of the actual problem.

Be able to answer, who are your customers and what are we trying to do for them.

## Identify the non-functional requirements

How will your customers use your system? What latency/availability requirements are you expecting? What are some of the other use cases you’ll want to support?

Do you have specific security requirements that need to be taken into account (customer information in particular) and will influence your design (for example, not all storage types can have customer data stored on it).

## Review your system and make sure you know how the existing code works

Then I review our system designs/look at our code/ask my team questions to make sure I understand what we're currently doing.

## Research what other people are doing/best practices

Next, I do research. For example, when learning about ML pipelines, I read google's rules of ml and hidden technical debt in machine learning (along with some other papers/best practices) to learn more about what other people were doing.

## Start at a high level

Then I start at super high level, and iterate on designs/ideas with boxes and arrows until I have the design more and more granular. I'll start with a very high level system design and eventually get down to the component level.

## Iterate a bunch of times and write things down so you don't forget

I'll come up with a few different solutions (some good, some off the wall bad) which I write down so I wouldn't forget. Keep track of the pros and cons so that other people can get a sense of the things your considered, and can potentially add additional “what about this problem” or “in version 3.0 this isn't an issue anymore and we can use this technology”. Then I started my doc with a summary and problem statement, and think about "will my solutions actually solve the problem". Then I draw some diagrams, and go through a few versions of that.

## Make sure you're actually solving the problem and haven't gone off in the wrong direction

Once I came upon a pretty simple solution for 1 use case, I think about how to generalize it for multiple use cases. I also spend some time here thinking about what kind of complexity and cost the genericness will add to our system.

## Make sure your dependencies can support your use case

If you're going to have a million tps, you need to make sure everything you're building upon can support it. Typically we verify this with a gameday or load test, but you also want to research before you start building.

## Start breaking it down into tasks

Then I clean up my diagrams a bit and think of how to implement a p0, and how that solution could be built over the next 2-3 months. This is an important step because when I'm actually thinking through what's required, sometimes I'll identify "oh shit this isn't going to work" problems.

## Try to come up with different phases so that you can incrementally roll it out and see value quickly instead of launching some large system 6 months later

Then I write out the p0, p1, p2 and the work required for all 3 phases. Work is pretty well scoped for p0, high level for p1 and pretty vague for p3 since I expect that we'll learn some things in p0 and we'll make some minor modifications to the plan.

## Review it with your team

Then I review the plan with my team to discuss what what they think, if they can think of any different solutions, are there any glaring flaws with my plan, are there any deal breakers, etc.

## Process Retrospective

After the design is implemented, I try to come back to the design and add a summary of what did/didn't work, any metrics/successes that came from the project.