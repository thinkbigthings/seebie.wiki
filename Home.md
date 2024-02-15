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
that provides a positive DX over one that does not. 
We need to ensure that developers are able to work with modern tools and
technologies that allow them to do their best work. 
Developers (the good ones, anyway) love to feel productive.



### Keep the build fast

If you notice the build getting slower, take the time to investigate why and remediate it.
Benefits of fast build times:
- we are more likely to run it frequently and catch bugs early
- we prevent context switching from having to wait for the build


### Keep all cycle times fast

The Cycle Time is the time it takes to go from an idea to a working feature in production.

Here though we are talking about developer cycles.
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

- Problems require time to fix: make every effort to prevent problems in the first place.
For example: Require branch protection rules to only allow or merge to master from PR, and disallow push to master.
- Institutional knowledge is best stored in writing, not in people's notoriously unreliable brains.
If you have to remember it, it's taking up space in your brain that could be used for other things.
Write it down. A culture of writing comes from the top. Write it down.
- Eliminate compiler warnings. When warnings become noise and are ignored, they can hide real issues.
- Eliminate TODO comments. When TODOs become noise and are ignored, they can hide real issues.
- Eliminate flaky tests. When tests failures become noise and are ignored, they can hide real issues.
Not to mention, they waste time and cause frustration. A flaky test is a broken test.
- Take advantage of automated security scans like Dependabot. Allowing it to 
automatically open PRs to fix security vulnerabilities is a big time saver and eliminates 
the manual work required to keep dependencies up to date.
- Remove dead or unused code. There is always a temptation to keep something "just in case"
when really the principle of YAGNI (You Ain't Gonna Need It) should be ayour guide.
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
- Maintain cohesion in your source code. Large files are a hint that the code is doing too much
and is probably not cohesive. There is no hard and fast rule, but a reasonable target is 200-300 lines.
An interesting metric is a plot of line counts across your source code, for example
`find reactjs/src -name '*.jsx' -exec wc -l {} + | awk '{print $1}' | sort -nr`
- Use consistency of coding approaches - if you change an approach in one place, 
change it everywhere before considering it done and moving on.
- Using AI appropriately: as a better Google, as a brainstorming partner, 
as a virtual tech lead to help you troubleshoot issues.
- Follow cloud native guidelines, see [https://12factor.net/ ](https://12factor.net/ )

