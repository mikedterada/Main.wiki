This is documenting my workflow while doing a design. It isn't intended to be a "you must do this", but rather, "this is how I do it, hopefully some of this can help you".

This started as a reddit post that I added some additional words to so it's in need of some cleanup, but I wanted to get an initial version of it written down.

## First, Identify the problem

I learn more about the problem first by talking with whatever SMEs we have, or by researching online. I document my findings and will discuss it with my team/pm/manager. Usually there is a lot of clarification about requirements here because I don't want to scope/design something different from what is actually desired. I try to be very careful about the [xy problem](https://en.wikipedia.org/wiki/XY_problem) because sometimes people will tell me the solution they've envisioned instead of the actual problem.

## Review your system and make sure you know how the existing code works

I'll also review our system designs/look at our code/ask my team questions to make sure I understand what we're currently doing.

## Research what other people are doing/best practices

For example, recently I started thinking about how to solve a problem we have with data potentially being bad. So first, I did research. I read google's rules of ml and hidden technical debt in machine learning (along with some other papers/best practices) to learn more about what other people were doing. I spent a bunch of time looking at other internal teams as well.

## Start at a high level

Then I start at super high level, and iterate on designs/ideas with boxes and arrows in something like drawio until I have the design more and more granular. I usually look for p0 quick wins, where we can do a super hacky version (hardcode some variables, use a suboptimal approach that can be implemented quickly, etc) to get out a prototype and see if we get results. I'll also start thinking about in a perfect world, given an infinite amount of time, what would this system look like with full automation and document that system as well.

## Iterate a bunch of times and write things down so you don't forget

Then, I looked at our system and thought about how/where we could put tests/validations and came up with a few different solutions which I wrote down so I wouldn't forget. Then I started my doc with a summary and problem statement, and thought about "will my solutions actually solve the problem". Then I drew some diagrams, and went through a few versions of that.

## Make sure you're actually solving the problem and haven't gone off in the wrong direction

Once I came upon a pretty simple solution for 1 piece of data, I made sure the solution would work for all of our datasets, then thought about how to generalize it between processed and unprocessed data, and outputs of our actual ML system.

## Review it with your team

Then I reviewed it with my team to discuss what what they think, if they can think of any different solutions, are there any glaring flaws with my plan, are there any deal breakers, etc.

## Start breaking it down into tasks

Then I cleaned up my diagrams a bit and thought of how to implement a p0, and how that solution could be built upon for the next 2-3 months until we have every input and output of our system testable. This is an important step because when you're actually thinking through what's required, sometimes you'll identify the "oh shit this isn't going to work" problems.

## Try to come up with different phases so that you can incrementally roll it out and see value quickly instead of launching some large system 6 months later

Then I wrote out the p0, p1, p2 and the work required for all 3 phases and scoped with the team.