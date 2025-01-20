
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


### Keep Feedback Loops Fast

Feedback loops are processes in software development that give new information
to the developer as a result of an action they took. Such loops could give the answers to questions like
"Did my change fix that bug" or "Did my change break another part of the system"
Some loops are longer than others, but each one needs to be as fast as it can possibly be.


#### Keep the build fast

Obtaining build output is a feedback loop that affects every developer every day, so it deserves special attention.
If you notice the build getting slower, take the time to investigate why and remediate it.
Other benefits of fast build times:
- We are more likely to run it frequently and catch bugs early
- We reduce context switching from having to wait for the build

#### Other feedback loops

- To see results of a change, the front end uses hot reload (Like Vite's HMR)
- To see the results of making changes to a test, favor running just the one test instead of a full build
- Favor running unit/integration tests in the IDE instead of the command line
- Favor using incremental builds instead of full builds
- Ensure that you can always debug frontend / backend in the IDE


### Keep tech up to date

Language, framework, and dependency upgrades have bug fixes and security fixes, and often include changes 
that allow you to simplify your code. This translates to spending less time discovering buggy behavior
in your technology and spending more time on features. 

Upgrades to runtimes (Java, Node, etc) have performance improvements 
that can make your builds and your code faster.

Upgrades to build tools often have performance improvements, 
and new features that can simplify your build and deployment process. 
Simplification reduces cognitive load.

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

#### Keep the code clean (keep it simple and understandable)
- Prioritize clarity over cleverness. Use comments to describe why, not what.
- Reduce Cyclomatic Complexity (the number of paths through the code)
- Reduce Cognitive Complexity (constructs that make code difficult to follow such as nested loops)
- Maintain cohesion in your source code. Large files are a hint that the code is doing too much
and is probably not cohesive. There is no hard and fast rule, but a reasonable target is 200-300 lines per file.
One interesting metric is a plot of line counts across your source code, for example
`find react/src -name '*.jsx' -exec wc -l {} + | awk '{print $1}' | sort -nr`
- Use consistency of coding approaches - if you change an approach in one place, 
change it everywhere before considering it done and moving on. If you only fix "the old way"
when you come across it by chance, you end up with multiple iterations (2? 3? 4?) of approaches
which is very confusing to newcomers and to your future self.

#### Work in small steps
- Define small units of work with well-defined boundaries and clear acceptance criteria.
  Small pieces of work are easier to understand and reason about, are easier to code, and are easier to test
  Use the story-splitting flowchart for help if you need ideas on how to split stories into smaller pieces.
  ![](story-splitting.png)
- Use Value Analysis to determine what is valuable,
  and do work in an order that builds abilities to do the next steps of work. 
- Write the simplest possible implementation that works. Remember that quote from Mark Twain?
  "I didn't have time to write a short letter, so I wrote a long one instead."
  Complexity is the enemy of good DX: Complexity is alluring and fun...
  But it is deceptive because it feels easy enough as you think through it, but when another developer
  (or you, 6 months later) has to work with it, all of that information and context is lost and must be recreated.
  Write code for the future reader, not for the present puzzle-solver.

#### Protect the Process

- Problems require time to fix: make every effort to prevent problems in the first place.
  Every time a problem happens (for various definitions of "problem"), do a Root Cause Analysis to ensure it never happens again.
  Developers figuring out why something broke in your infrastructure or why code was
  merged to the wrong branch introduces cognitive load and wastes time and energy that could
  have been spent developing the product.
- Institutional knowledge is best stored in writing, not in people's notoriously unreliable brains.
  Write it down. And then talk about it: Because shared documents are not shared understanding!
- Promote Cross-functional Pairing Sessions: pairing sessions between developers and other team members 
  (e.g., QA, UX/UI designers) will foster a deeper understanding of different aspects of the product development cycle, 
  reducing silos and improving collaboration.
- Feedback Culture: Always ask for constructive feedback and encourage open communication, 
  where developers feel encouraged to share ideas and improvements not just on the codebase 
  but on processes and tools as well.

#### Use the best tooling you can get your hands on

- Pay for the full commercial versions of your development tools, especially your IDE.
  The time saved by using a better tool is worth the cost.
- Take advantage of automated security scans like Dependabot. It automatically opens PRs
  to fix security vulnerabilities, so all you have to do is see it in the PR list when you are checking
  on PRs anyway, review it, and merge. It is a big time saver and eliminates the manual work required to discover
  security issues and keep dependencies up to date.
- Use AI appropriately. At development time you can ask it questions as if it were a "Better Google",
  brainstorm with it about your ideas, and ask it about bugs and errors you're seeing
  so that it can help you troubleshoot issues. 
  The obvious caveat is: don't accept its code at face value, we need to trust but verify.
- Another point about AI: it's not just there to write code. I've also asked it questions to clarify technical directions, e.g.  
  "For programming I believe in simplicity as a driving force in decision-making. What do you think is simpler 
  in terms of complexity of configuration, complexity of testing, and cognitive load on the developer? Option 1, 2, or 3?"
  And it gives quite a nice reasoning about the options - most of which you've thought of but which can be well 
  laid out and help to clarify your position.
