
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
  We need to ensure that developers are able to work with the tools,
  technologies, and processes that allow them to do their best work.
  Developers (the good ones, anyway) LOVE to feel productive.

Github did some [research about how good DX (Developer Experience) increases productivity](https://github.blog/2024-01-23-good-devex-increases-productivity).
They found that developers are more productive when they have:
reduced cognitive load (quality docs, friction free processes)
fast feedback loops (build time, test time, among others), and ability to achieve a flow state 
(regular 1-2 hour blocks of distraction-free time). 

For a much more comprehensive examination of the wide variety of developer productivity metrics 
(so we can measure how much developer productivity improves as a result of good developer experience) 
see [developer productivity metrics at 17 companies](https://newsletter.pragmaticengineer.com/p/measuring-developer-productivity-bae) 

Following are some specific things we can do to maintain a good developer experience.


### Keep Feedback Loops Fast

Feedback loops are processes in software development that give new information
to the developer as a result of an action they took. Such loops could give the answers to questions like
"Does my code compile", "Did my change fix that bug", or "Did my change break another part of the system"
Some loops are longer than others, but each one needs to be as fast as it can possibly be.


#### Keep the build fast

Obtaining build output is a feedback loop that affects every developer every day, so it deserves special attention.
If you notice the build getting slower, take the time to investigate why and remediate it.
Other benefits of fast build times:
- We are more likely to run it frequently and catch bugs early
- We reduce context switching from having to wait for the build

I have personally witnessed build times get longer and longer, 
and everybody shrugs and says "it's ok if it's only a little slower now."
Eventually we have software that takes HOURS to build. This has a massive impact on developer productivity as engineers
struggle to context shift between features or activities.

#### Other feedback loops

"What happens when I change this code in this way?" is a question engineers are asking all day every day.
This kind of feedback begs to be as fast as possible.
- To see instantaneous results of a UI change, the front end can use hot reload (Like Vite's HMR)
- To see what's happening in the software under the hood, ensure that you can always debug 
  the frontend / backend in the IDE. I have worked on multiple large systems - for companies you would recognize -
  where it was impossible to run the software through the debugger to see what's happening, 
  instead relying on logging (a basic and often less efficient debugging approach) 
  which gives us only a slow and limited view of the internals.
- Test results also deserve to be fast. To see the results of making changes to a test, 
  favor running just the one test or an [incremental build](https://blog.gradle.org/introducing-incremental-build-support) 
  instead of the full build.


### Keep tech up to date

Language, framework, and dependency upgrades have bug fixes and security fixes, and often include changes 
that allow you to simplify your code. This translates to spending less time discovering buggy behavior
in your technology and spending more time on features. 

Upgrades to runtimes (Java, Node, etc) have performance improvements 
that can make your software and your builds run faster.

Upgrades to build tools often have performance improvements, 
and include new features that can simplify your build and deployment process. 
Again, simplification reduces cognitive load. Embrace your upgrades.

#### ... But not TOO up to date

Moving to bleeding edge beta versions of your libraries and frameworks 
can waste time tracking down bugs that will likely be resolved by the GA (General Availability) version.
Use the latest versions of everything that you can, but stick with GA versions.

Exceptions to the rule should be very clearly articulated. 
For example if your product absolutely requires functionality from a library or framework
that is not quite released, and you really do need to work with it to accomplish your product
feature or bug fix.


### Reduce cognitive load

#### Eliminate noise
- Eliminate compiler warnings and resolve or remove TODO comments. 
  When warnings and comments become noise and are ignored, they can hide real issues.
- Eliminate flaky tests. When tests failures become noise and are ignored, they can hide potentially dangerous issues.
  I have witnessed developers just rerunning broken builds to get a green build so they can merge. They
  have been overwhelmed by the frustration of flaky tests and given up hope. But we can't give up,
  a flaky test is a broken test. It should be fixed or deleted if it is removing more value than it adds.
- Remove dead or unused code. There is always a temptation to keep something "just in case"
  when really the principle of YAGNI (You Ain't Gonna Need It) should be your guide.
  The cognitive load of seeing the code, remembering that it's unused (or worse, wondering if it's unused)
  and deciding to move on, are all work that your brain has to do that adds to the overall cognitive load
  of development on the project.

#### Keep the code clean (keep it simple and understandable)
- Prioritize clarity over cleverness. Use comments to describe why, not what.
- Reduce Cyclomatic Complexity (the number of paths through the code)
- Reduce Cognitive Complexity (constructs that make code difficult to follow such as nested loops)
- Maintain cohesion in your source code. Large files are a hint that the code is doing too much
  and is probably not cohesive. There is no hard and fast rule, but if I saw a file with 1000 lines I would be asking
  myself if it could be refactored.
  If you don't have code quality tooling like SonarQube, you can get interesting ideas for starting points 
  by calculating line counts across your source code, for example we could grab this data and plot it
  `find react/src -name '*.tsx' -exec wc -l {} + | awk '{print $1}' | sort -nr`
- Use consistency of coding approaches - if you change an approach in one place, 
change it everywhere before considering it done and moving on. If you only fix "the old way"
when you come across it by chance, you end up with multiple iterations (2? 3? 4?) of approaches
which is very confusing to newcomers and to your future self. I have seen projects where there were multiple techniques
or libraries to accomplish the same thing, resulting in confusion / debates / disagreements about which was "best."

#### Work in small steps
- Define small units of work with well-defined boundaries and clear acceptance criteria.
  Small pieces of work are easier to understand and reason about, are easier to code, and are easier to test
  Use the story-splitting flowchart for help if you need ideas on how to split stories into smaller pieces.
  ![](story-splitting.png)
- Use User Story Mapping to determine what is most valuable, 
  and do work in an order that builds up the ability to do the next steps of work. For example:
  if you use REST endpoints and are thinking about changing some paths, consider first doing that HATEOAS upgrade
  that keeps being deferred, because subsequent changes to urls will be easier.
- Write the simplest possible implementation that works. Remember that quote from Mark Twain?
  "I didn't have time to write a short letter, so I wrote a long one instead."
  Complexity is the enemy of the good enough, and it is definitely the enemy of good DX. 
  Complexity is alluring and fun...
  But it is deceptive because it feels easy enough as you think through it, but when another developer
  (or you, 6 months later) has to work with it, all of that information and context is lost and must be recreated.
  Please write code for the future reader, not for the present puzzle-solver.

#### Protect the Process

- Problems require time to fix: make every effort to prevent problems in the first place.
  Every time a problem happens (for various definitions of "problem"), 
  do a Root Cause Analysis (RCA) to find out why something REALLY happened and to ensure it never happens again. 
  RCA can operate with the [Five Why's](https://en.wikipedia.org/wiki/Five_whys) technique.
  Developers figuring out for the second (or third, or fourth...) time why something broke in your infrastructure or why code was
  merged to the wrong branch introduces cognitive load and wastes time and energy that could
  have been spent developing the product.
- Institutional knowledge is best stored in writing, not in people's notoriously unreliable brains.
  Write it down. And then talk about it: Because shared documents are not shared understanding!
- Feedback Culture: Always ask for constructive feedback and encourage open communication, 
  where developers feel encouraged to share ideas and improvements not just on the codebase 
  but on processes and tools as well.

#### Use the best tooling you can get your hands on

- Use AI appropriately. At development time you can ask it questions as if it were a "Better Google",
  brainstorm with it about your ideas, and ask it about bugs and errors you're seeing
  so that it can help you troubleshoot issues.
  The obvious caveat is: don't accept its code at face value, we need to trust but verify.
- Another point about AI: it's not just there to write code. I've also asked it questions to clarify technical directions, e.g.  
  "For programming I believe in simplicity as a driving force in decision-making. What do you think is simpler
  in terms of complexity of configuration, complexity of testing, and cognitive load on the developer? Option 1, 2, or 3?"
  And it gives quite a nice reasoning about the options - most of which you've thought of but which can be well
  laid out and help to clarify your position.
- Pay for the full commercial versions of your development tools, especially your IDE and any AI tools like GitHub Copilot.
  The time saved by using a better tool is worth the cost.
- Take advantage of automated security scans like Dependabot. It automatically opens PRs
  to fix security vulnerabilities, so all you have to do is see it in the PR list when you are checking
  on PRs anyway, review it, and merge. It is a big time saver and eliminates the manual work required to discover
  security issues and keep dependencies up to date.

