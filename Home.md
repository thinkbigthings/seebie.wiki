Welcome to the seebie wiki!

![deployment pic](https://github.com/thinkbigthings/seebie/actions/workflows/deploy-on-push-to-master.yml/badge.svg)

# Welcome to Seebie Development

This wiki is the dev guide for the Seebie project. 
It contains detailed technical information about the project,
as well as more general guiding principles for development.

As a side project with very little time and resources available, 
it serves as an exercise in efficiency and how to get the most out of limited resources.

This wiki is broken out into several sections:
- [Project](Dev-Guide---Project.md) - General information about the project: dev process, debugging, deploying, etc.
- [DevEx](Dev-Guide---DevEx.md) - Developer Experience specifics that make us more efficient
- [Backend](Dev-Guide-‐-Backend.md) - Backend details on how to test and run the server, security, upgrades, etc.
- [Frontend](Dev-Guide-‐-UI.md) - Frontend details on themes, icons, dependency upgrades, etc.

## Guiding Principles

See the [developer experience section](Dev-Guide---DevEx.md) for specific guidance on developer experience.

We know how to build the software in a cloud native fashion by keeping in mind things like 
[12 Factor App](https://12factor.net) and [Fallacies of Distributed Computing](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing).


We know how to organize our processes to build software with things like
[Trunk Based Development](https://trunkbaseddevelopment.com/), 
[Continuous Delivery](https://continuousdelivery.com/).
and - if not Scrum - at least the timeless principles in the [Agile Manifesto](https://agilemanifesto.org/principles.html)

Finally, monitoring how we're doing and constantly improving is a key part of any process.
We can use concrete metrics such as the 
[DORA Metrics](https://cloud.google.com/blog/products/devops-sre/using-the-four-keys-to-measure-your-devops-performance)
