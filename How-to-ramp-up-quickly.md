# Summary

Joining a new team is difficult, and documentation is often sparse. Here are some strategies to ramp up faster.

## Read and print out the overall architecture diagram

Read and print out the overall architecture diagram and keep that at your desk so you can reference the high level stuff until it's all in your head. If this document doesn't exist, start documenting the architecture. At the very least start documenting the high level business functions. Who are your customers and how do they interact with your product? How do their interactions work with your tech stack? Start with boxes and arrows for major components. Maybe all you understand right now is website -> service -> db -> service -> website. That's fine, it's still useful. Just keep iterating on it.

## Read and document basic how to use the service

Read all of the runbooks/how tos that your team has. For everything that doesn't exist, document how to use/test. Add instructions to READMEs or wikis, create run books. Pretty much every time you do something that takes forever, it shouldn't take the next person forever. Create backlog items for shit that absolutely sucks or you have fucked up hacks to make things work.

## Look at your important metrics

Look at your important metrics and get a sense of what the team considers important, and where your errors are. If there isn't a dashboard/metric page? Add metrics everywhere. Who uses your system? Are most of these apis unused? Do you have massive traffic? This helps you to prioritize things improvements/fixes/etc.

## Learn about the business

Look at the key business metrics so you can see how the business is doing. If you aren't profitable, spending a lot of time on infrastructure and integration tests is likely not going to be a priority. Understand that you need to be flexible as the business changes. A scrappy startup is different from an established business where failure will literally break the internet.

## Alarms

Pay attention to your alarms. What alarms are there? Does it make sense given the architecture/metrics? Do these alarms actually exist? If no, add alarms everywhere. What is breaking? Are your apis failing all the time? Do you have 4xx/5xx all over? Track that shit.

## Dashboards

Create dashboards so you can see your metrics and alarms. Also, management tends to do better with dashboards because they can see things.

# Recap

* Read and print out the overall architecture diagram
* Read and document basic how to use the service
* Look at/create your important metrics
* Look at/create Alarms
* Look at/create Dashboards