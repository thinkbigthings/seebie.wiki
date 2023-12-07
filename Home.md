Welcome to the seebie wiki!

![deployment pic](https://github.com/thinkbigthings/seebie/actions/workflows/deploy-on-push-to-master.yml/badge.svg)

# Welcome to Seebie Development

This wiki is the dev guide for the Seebie project. 
It contains detailed technical information about the project,
as well as more general guiding principles for development.

As a side project with very little time and resources available, 
it serves as an exercise in efficiency and how to get the most out of limited resources.
Let the principles guide the way.

# Developer Experience (DX)

There are some principles of working on this project that make development really efficient and enjoyable.

## What is DX?

There is no shortage of articles on the internet about developer experience, 
but to make a succinct statement here:
- When developers have high quality tools and efficient workflows,
they can focus on the problems of delivering high quality software rather than the
problems of dealing with inadequate resources or high-friction processes. 
- A great developer experience is critical for great developers.
In a competitive job market, developers are more likely to choose and stay at a company 
that provides a positive DX over one that ensures they able to work with modern tools and
technologies that allow them to do their best work. Developers (the good ones, anyway) love to feel productive.

## What are specific examples of DX on this project?

### Invest the time to keep tech up to date

Framework and dependency upgrades have bug fixes and simplify your code. This translates to less
time spent on bugs and more time spent on features. Specific examples: 
- Migrating to Vite from CRA fixed an offline bug I never got around to fixing 
but which had been causing friction in UI development 
- Upgrading to Spring Boot 3.2 introduced RestClient which motivated me to replace my home-grown client with it,
enabling the deletion of hundreds of lines of code and simplifying the code that remained, and leaving 
an approach that is documented online and has a community of people who can help you when you get stuck
- The Spring Boot upgrade also introduced improved support for Testcontainers which reduced configuration
and some manual dev work (managing leftover containers).

### Invest the time to keep the build fast

If you notice the build getting slower, take the time to investigate why and remediate it.
Benefits of small build times:
- more likely to run it frequently and catch bugs early
- keep the work context in mind instead of context switching from having to wait for the build

Specific examples: 
- When upgrading Testcontainer support, the builds were taking longer (50s for tests went to ~70s, 
a nearly 50% increase) due to the default setup, and I did the work to restore the original time.
- When refactoring GitHub actions, using reusable workflows involved passing more data around 
and the deployment build went from 2m to 3.5m, I did the work to redesign them to reuse work at the right place and time 
to restore deployment time back to 2m. 
- These things continuously add up unless you constantly pay attention to them.

### Reduce cognitive load

- Take advantage of things like Dependabot. Allowing it to 
automatically open PRs to fix security vulnerabilities is a big time saver and eliminates 
the manual work required to keep dependencies up to date.
- Remove dead or unused code. There is always a temptation to keep something "just in case"
when really the principle of YAGNI (You Ain't Gonna Need It) should be your guide.
- Define small pieces of work with well-defined boundaries. Use Value Analysis to determine what is valuable and
do work in an order that builds abilities to do the next steps of work.
- Write the simplest possible implementation that works. Remember that quote from Mark Twain?
"I didn't have time to write a short letter, so I wrote a long one instead."
Complexity is the enemy of DX: Complexity is alluring, it is fun, it makes you feel smart... 
But it is deceptive because it feels easy enough as you think through it, but when another developer
(or you, 6 months later) has to work with it, all of that information and thought is lost.
Write for the future reader, not for the present puzzle-solver.
- Prioritize clarity over cleverness. Use comments to describe why, not what. Eschew cyclomatic complexity.
- Consistency of coding approaches - if you change an approach in one place, 
change it everywhere before considering it done and moving on.
- Using AI appropriately, as a better Google, as a brainstorming partner, 
as a virtual tech lead to help you troubleshoot issues.
- Following cloud native guidelines, see CNCF, and [https://12factor.net/ ](https://12factor.net/ )

