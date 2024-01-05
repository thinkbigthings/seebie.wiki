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



### Keep the build fast

If you notice the build getting slower, take the time to investigate why and remediate it.
Benefits of fast build times:
- we are more likely to run it frequently and catch bugs early
- we prevent context switching from having to wait for the build


### Keep all cycle times fast

The build needs to be fast, that's a given. But there are other cycles that need to be fast too.
- To see results of a change, the front end uses hot reload 
- To see the results of making changes to a test, favor running just the one test instead of a full build
- Favor running unit/integration tests in the IDE instead of the command line
- Favor using incremental builds instead of full builds
- Ensure that you can always debug front/back end in the IDE


### Keep tech up to date

Framework and dependency upgrades have bug fixes and simplify your code. This translates to less
time spent on bugs and more time spent on features. 

Upgrades to runtimes like Java and Node have performance improvements 
that can make your builds and your code run faster.

Build tools often have performance improvements, 
and new features that can simplify your build and deployment process.


### Reduce cognitive load

- Eliminate warnings. When warnings become noise and are ignored, they can hide real issues.
- Eliminate TODO comments. When TODOs become noise and are ignored, they can hide real issues.
- Take advantage of automated security scans like Dependabot. Allowing it to 
automatically open PRs to fix security vulnerabilities is a big time saver and eliminates 
the manual work required to keep dependencies up to date.
- Remove dead or unused code. There is always a temptation to keep something "just in case"
when really the principle of YAGNI (You Ain't Gonna Need It) should be your guide.
The cognitive load of seeing the code, remembering that it's unused (or worse, wondering if it's unused)
and deciding to move one, are all steps of friction that add up to the overall cognitive load 
of development on the project.
- Define small pieces of work with well-defined boundaries. Use Value Analysis to determine what is valuable and
do work in an order that builds abilities to do the next steps of work.
- Write the simplest possible implementation that works. Remember that quote from Mark Twain?
"I didn't have time to write a short letter, so I wrote a long one instead."
Complexity is the enemy of DX: Complexity is alluring and fun... 
But it is deceptive because it feels easy enough as you think through it, but when another developer
(or you, 6 months later) has to work with it, all of that information and context is lost.
Write for the future reader, not for the present puzzle-solver.
- Prioritize clarity over cleverness. Use comments to describe why, not what. Eschew cyclomatic complexity.
- Use consistency of coding approaches - if you change an approach in one place, 
change it everywhere before considering it done and moving on.
- Using AI appropriately: as a better Google, as a brainstorming partner, 
as a virtual tech lead to help you troubleshoot issues.
- Following cloud native guidelines, see CNCF, and [https://12factor.net/ ](https://12factor.net/ )

