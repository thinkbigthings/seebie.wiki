Welcome to the seebie wiki!

![deployment pic](https://github.com/thinkbigthings/seebie/actions/workflows/deploy-on-push-to-master.yml/badge.svg)

# Developer Experience (DX)

There are some principles of working on this project that make development really efficient and enjoyable.

## What is DX?

There is no shortage of articles on the internet about developer experience, 
but to make a succinct statement here:
- When developers have high quality tools and efficient workflows,
they can focus on the problems of delivering high quality software rather than the
problems of dealing with inadequate resources or high-friction processes. 
- A great developer experience is critical for great developers.
In a competitive job market, developers are more likely to choose a company that provides a positive DX over one that
does not. And once they are on board, they are more likely to stay if they are able to work with modern tools and
technologies that allow them to do their best work. Developers (the good ones, anyway) love to feel productive.

## What are specific examples of DX?

Take the time to upgrade your tech - it has bug fixes and simplifies your code, both of which means less
time spent on bugs and more time spent on features. Specific examples: 
- Migrating to Vite from CRA fixed an offline bug I never got around to fixing 
but which had been causing friction in UI development 
- Upgrading to Spring Boot 3.2 introduced RestClient which motivated me to replace my home-grown client with it,
enabling the deletion of hundreds of lines of code and simplifying the code that remained, and leaving 
an approach that is documented online and has a community of people who can help you when you get stuck
- The Spring Boot upgrade also introduced improved support for Testcontainers which reduced configuration
and some manual dev work (managing leftover containers).

Keep the build fast: if you notice it getting slower, take the time to investigate why and remediate it.
Specific examples: 
- When upgrading Testcontainer support, the builds were taking longer (50s for tests went to ~70s, 
a nearly 50% increase) due to the default setup, and I did the work to restore the old time.
- When refactoring GitHub actions, using reusable workflows involved passing more data around 
and the deployment build went from 2m to 3.5m, I did the work to redesign them to reuse work at the right place and time 
to restore deployment time back to 2m. 
- These things continuously add up unless you constantly pay attention to them.

Reduce cognitive load
- Small pieces of work, well-defined boundaries of work
- Consistency of coding approaches - if you change an approach in one place, 
- change everywhere before considering it done and moving on.
- Using AI appropriately
- Following cloud native guidelines, see CNCF, and [https://12factor.net/ ](https://12factor.net/ )

