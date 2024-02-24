Welcome to the seebie wiki!

![deployment pic](https://github.com/thinkbigthings/seebie/actions/workflows/deploy-on-push-to-master.yml/badge.svg)

# Welcome to Seebie Development

This wiki is the dev guide for the Seebie project. 
It contains detailed technical information about the project,
as well as more general guiding principles for development.

As a side project with very little time and resources available, 
it serves as an exercise in efficiency and how to get the most out of limited resources.

# Developer Experience (DX)

There are some principles of working that make development efficient and enjoyable.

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

Github did some [research about how good DX (Developer Experience) increases productivity](https://github.blog/2024-01-23-good-devex-increases-productivity).
They found that developers are more productive when they have:
reduced cognitive load (quality docs, friction free processes)
fast feedback loops (build time, test time, among others), and ability to achieve a flow state 
(1-2 hour blocks of distraction-free time). 

For a much more comprehensive examination of the wide variety of developer productivity metrics 
(so we can measure how much developer productivity improves as a result of good developer experience) 
see [developer productivity metrics at 17 companies](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity-bae) 

Following are some specific things we can do to maintain a good developer experience.


### Keep all feedback loops fast

Feedback loops are processes in software development that give new information
to the developer as a result of an action they took. Some loops are longer than others,
but each one needs to be as fast as it can possibly be.

Some examples of shortening feedback loops include:
- To see results of a change, the front end uses hot reload (Like Vite's HMR)
- To see the results of making changes to a test, favor running just the one test instead of a full build
- Favor running unit/integration tests in the IDE instead of the command line
- Favor using incremental builds instead of full builds
- Ensure that you can always debug frontend / backend in the IDE


### Keep the build fast

Obtaining build output is a feedback loop that affects every developer every day, so it deserves special attention. 
If you notice the build getting slower, take the time to investigate why and remediate it.
Other benefits of fast build times:
- We are more likely to run it frequently and catch bugs early
- We reduce context switching from having to wait for the build

### Keep tech up to date

Language, framework, and dependency upgrades have bug fixes and security fixes, and often include changes 
that allow you to simplify your code. This translates to spending less time discovering buggy behavior
in your technology and spending more time on features. 

Upgrades to runtimes (Java, Node, etc) have performance improvements 
that can make your builds and your code faster.

Upgrades to build tools often have performance improvements, 
and new features that can simplify your build and deployment process. 
Simplification can reduce cognitive load.


### Reduce cognitive load - use the best tooling you can get your hands on

- Problems require time to fix: make every effort to prevent problems in the first place.
For example: Require branch protection rules to only allow or merge to master from PR, and disallow push to master.
- Institutional knowledge is best stored in writing, not in people's notoriously unreliable brains.
Write it down.
- Take advantage of automated security scans like Dependabot. Allowing it to 
automatically open PRs to fix security vulnerabilities is a big time saver and eliminates 
the manual work required to discovery security issues and keep dependencies up to date.
- Using AI appropriately: as a better Google, as a brainstorming partner,
  as a virtual tech lead to explain code and help you troubleshoot issues.
  But don't accept its code at face value: you need to trust but verify.

### Reduce cognitive load - work in small pieces
- Small pieces of work are easier to understand and reason about, are easier to code, and are easier to test
- Define small pieces of work with well-defined boundaries. Use Value Analysis to determine what is valuable,
and do work in an order that builds abilities to do the next steps of work. Use the 
story-splitting flowchart for help if you need ideas on how to split stories into smaller pieces.
![](story-splitting.png)
- Write the simplest possible implementation that works. Remember that quote from Mark Twain?
"I didn't have time to write a short letter, so I wrote a long one instead."
Complexity is the enemy of DX: Complexity is alluring and fun... 
But it is deceptive because it feels easy enough as you think through it, but when another developer
(or you, 6 months later) has to work with it, all of that information and context is lost and must be recreated.
Write for the future reader, not for the present puzzle-solver.

### Reduce cognitive load - eliminate noise
- Eliminate compiler warnings. When warnings become noise and are ignored, they can hide real issues.
- Eliminate TODO comments. When TODOs become noise and are ignored, they can hide real issues.
- Eliminate flaky tests. When tests failures become noise and are ignored, they can hide real issues.
  Not to mention, they waste time and cause frustration to developers rerunning builds to get a green build.
  A flaky test is a broken test.
- Remove dead or unused code. There is always a temptation to keep something "just in case"
  when really the principle of YAGNI (You Ain't Gonna Need It) should be your guide.
  The cognitive load of seeing the code, remembering that it's unused (or worse, wondering if it's unused)
  and deciding to move on, are all work that your brain has to do that adds to the overall cognitive load
  of development on the project.

### Reduce cognitive load - keep the code clean (keep it simple and understandable
- Prioritize clarity over cleverness. Use comments to describe why, not what.
- Keep Cyclomatic Complexity low. 
- Keep Cognitive Complexity low.
- Maintain cohesion in your source code. Large files are a hint that the code is doing too much
and is probably not cohesive. There is no hard and fast rule, but a reasonable target is 200-300 lines per file.
One interesting metric is a plot of line counts across your source code, for example
`find reactjs/src -name '*.jsx' -exec wc -l {} + | awk '{print $1}' | sort -nr`
- Use consistency of coding approaches - if you change an approach in one place, 
change it everywhere before considering it done and moving on. If you only fix "the old way"
when you come across it by chance, you end up with multiple iterations (2? 3? 4?) of approaches
which is very confusing to newcomers and to your future self.


