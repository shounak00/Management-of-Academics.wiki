# IDE(Integrated development environment)

An integrated development environment (IDE) is a software application that provides comprehensive facilities to computer programmers for software development. An IDE normally consists of a source code editor, build automation tools, and a debugger.

IDEs may provide advanced support for code search: in order to find class and function declarations, usages, variable and field read/write, etc. IDEs can use different kinds of user interface for code search, for example form-based widgets and natural-language based interfaces.

# IDE's
- Code blocks
- Net beans
- Android stdio
- PyCharm
- XAMP
- Intellij

# Reasons of using these IDE
- Our members are familiar with these and will be able to work fluently on them.
- Increased Efficiency – faster coding with less effort
- Collaboration – A group of programmers can easily work together within an IDE
- Project Management – Program resources are easily



# Introduction
Unit testing, a testing technique using which individual modules are tested to determine if there are any issues by the developer himself. It is concerned with functional correctness of the standalone modules.

The main aim is to isolate each unit of the system to identify, analyze and fix the defects.

# Unit Testing - Advantages:
- Reduces Defects in the Newly developed features or reduces bugs when changing the existing functionality.

- Reduces Cost of Testing as defects are captured in very early phase.

- Improves design and allows better refactoring of code.

- Unit Tests, when integrated with build gives the quality of the build as well.


# Tools

- xUnit
- JUnit
- NUnit
- TestNG


## xUnit

### Advantages
- It Free, open source, community-focused unit testing tool for the .NET Framework
- These frameworks derive their structure and functionality from Smalltalk’s SUnit. Following its introduction in Smalltalk, the framework was ported to Java and it gained wide popularity
- Works with CodeRush, TestDriven.NET, ReSharper and Xamarin.

### Disadvantages
- XUnit does not appear to have explicit built-in support for external data source-based testing.

## JUnit

### Advantages
- Programmers become more productive
- Increase the Quality of the developed code.
- Easily run regression tests, i.e. run your tests again and again.
- You could write the tests before writing the code.
- Can be composed into a hierarchy of test suits.

### Disadvantages

- JUnit has disadvantages in different testing areas, a major one being that it can only run tests on one JVM (Java virtual machine).

## TestNG

### Advantages
- It gives the facility to produce HTML Reports of implementation.
- Annotation have made testers life easier.
- Test case can be Prioritized and Grouped more easily.
- It makes Parallel testing easier.
- Logs can be generated.
- It makes Data Parameterization possible.

### Disadvantages

- simplified

## NUnit

### Advantages
- fast
- test isolation
- environment isolation - use Mock Object-s
- unit testing gives you a safety net when programmers refactor or add functionality
- unit tests can be used as documentation for other programmers
development process becomes more flexible.

### Disadvantages
- Unnecessary Unit Tests can lead to considerably high maintenance cost to your overall project.


## Others:

Some language has built in support on unit testing like Python, Matlab , Apex , Ruby, Rust and D. In built in support it is easier to develop the project and complete unit testing at same interface.
Disadvantage would be not being to do developing efficiently.



# Introduction
In software engineering, Continuous Integration (CI) is the practice of merging all developer working copies to a shared mainline several times a day.Continuous Integration (CI) is a development practice that requires developers to integrate code. Grady Booch first proposed the term CI in his 1991 method, although he did not advocate integrating several times a day. Extreme programming (XP) adopted the concept of CI and did advocate integrating more than once per day – perhaps as many as tens of times per day. 

# Advantages
- Integration bugs are detected early and are easy to track down due to small change sets. This saves both time and money over the lifespan of a project.
- Avoids last-minute chaos at release dates, when everyone tries to check in their slightly incompatible versions
- When unit tests fail or a bug emerges, if developers need to revert the codebase to a bug-free state without debugging, only a small number of changes are lost (because integration happens frequently)
- Constant availability of a "current" build for testing, demo, or release purposes

With continuous automated testing benefits can include:

- Enforces discipline of frequent automated testing
- Immediate feedback on system-wide impact of local changes
- Software metrics generated from automated testing and CI (such as metrics for code coverage, code complexity, and feature completeness) focus developers on developing functional, quality code, and help develop momentum in a team

# Tools
- TeamCity
- Travis
- Jenkins
- GoCD
- Gitlab


## GitLab CI

### Advantages:
-  It is an integral part of the open-source Rails project GitLab and a free hosted service.
- It  can run on Windows, Linux, OSX, FreeBSD, and Docker.
-  It can run multiple jobs concurrently.

### Disadvantages:
-  GitLab is open core and anyone can contribute changes directly to the codebase.

## Jenkins

### Advantages:
- Jenkins is an open-source CI tool written in Java.
- Flexible.
- Jenkins plugin list is very comprehensive.
- Jenkins prides itself on distributing builds and test loads on multiple machines.
- Easy installation.

### Disadvantages:
- UI Interface is very intuitive.
- Configuration is a bit confusing.
- Errors messages are not very clear about what went wrong.

## Tarvis

### Advantages:
- Comes with free cloud-based hosting that requires no maintenance or administration
- Capable of running tests on Linux and Mac OS X simultaneously
- Supports the following languages: Android, C, C#, C++, Clojure, Crystal, D, Dart, Erlang, Elixir, F#, Go, Groovy, Haskell, Haxe, Java, JavaScript (with Node.js), Julia, Objective-C, Perl, Perl6, PHP, Python, R, Ruby, Rust, Scala, Smalltalk and Visual Basic
- Lightweight and easy to set up
- Free for open source projects
- No dedicated server needed
- Build matrix feature

### Disadvantages:
- Enterprise plans come with a cost
- Limited options for customization

## TeamCity

### Advantages
- TeamCity provides a great integration with git, especially Bitbucket.
- When a new code release (build) fails TeamCity has a great tool for investigation and troubleshooting.
- TeamCity provides a user-friendly interface. While some technical knowledge is required to use TeamCity, the design helps simply things.

### Disadvantages
- Upgrading TeamCity is a long and manual process.
- Java skills are needed to fully utilize TeamCity, although they are not necessary for basic or medium-level use.

## GoCD

### Advantages
- Easy Setup for deployment pipeline
- Environment Variables for each step
- Supports both Windows and Linux agent
- Highly customizable

## Disadvantages
- UI can be improved
- Location for settings can be re-arranged
- API for setting up pipeline



# Introduction
GitLab is a web-based DevOps lifecycle tool that provides a Git-repository manager providing wiki, issue-tracking and CI/CD pipeline features, using an open-source license, developed by GitLab Inc.

The code was originally written in Ruby, with some parts later rewritten in Go, initially as a source code management solution to collaborate with his team on software development. It later evolved to an integrated solution covering the software development life cycle, and then to the whole DevOps life cycle. The current technology stack includes Go, Ruby on Rails and Vue.js.

It follows an open-core development model where the core functionality is released under an open source (MIT) license while the additional functionality is under a proprietary license.

# Why use Gitlab

- Free CI/CD pipeline included

GitLab comes with a powerful and well-integrated Continuous Integration (CI) and Continuous Deployment (CD) pipeline. With GitHub, we would have to pay for and manually integrate an external CI service such as CircleCI.

- Free container registry

We’re big believers in dockerizing everything. GitLab has a built-in docker registry for each repository, no configuration required. With GitHub, we’d again have to set up and pay for a third-party service to manage our docker images.

- Kubernetes integration

We love how Kubernetes simplifies our infrastructure management. So we were more than excited when GitLab released their Kubernetes integration because it’s a natural fit for our workflow.

- Review apps

We deploy every branch on every commit into its own review app. This is an immense improvement to our QA workflow because we can conduct all quality assurance directly in the actual feature branch before merging it back to the master branch. We’ve found that this process brought our QA and Dev team closer together and made the collaboration much more efficient.

- Better project management

While GitHub does offer some project management tools, we find GitLab’s boards and issue management more extensive and better suited to our workflows. Some examples would be burndown charts, group milestones, issue due dates, moving issues between projects, or the issue CSV export.

- Superior data portability

GitLab can import projects and issues from more sources than GitHub and it allows us to export our projects to other systems.

- Integrated monitoring

GitLab helps us collect performance metrics for both servers as well as our applications. It quickly lets us determine the impact of merging a particular branch and keep an eye on our production systems without ever leaving GitLab.

- Quick actions

We love GitLab’s quick actions and frequently catch ourselves trying to use them on GitHub as well — only to find that they don’t work.

- Inline commenting and discussion resolution

We find reviewing merge requests (“MRs”) with GitLab more effective due to the discussion resolution feature, which allows us to keep a more manageable overview about which code review feedback has already been addressed, and what’s still left to do
