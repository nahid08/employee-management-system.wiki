## CI is a method that enhances the quality of the code. It is a software engineering method that merges all developers working copies in a shared manner and environment.

## It isolates the changes that are done immediately and report at the same time whenever they are added to a larger code base. 

## The main objective of Continuous Integration is to provide rapid feedback when any defect is found in the code base and correct it as soon as possible. It automates the testing process on a server and provides automatic reporting to the user.

#1) Jenkin

    Advantages: 

* It is open source and it is user-friendly, easy to install and does not require additional installations or components.
*It is open source and it is user-friendly, easy to install and does not require additional installations or components.
* It is free of cost.
* Platform Independent. Jenkins is available for all platforms and different operating systems, whether OS X, Windows or Linux.
* Most of the integration work is automated. Hence fewer integration issues. This saves both time and money over the lifespan of a project.

    Disadvantages:
* UI Interface is't very intuitive.
* Configuration is a bit confusing.
* Errors messages are not very clear about what went wrong.

#2)Buildbot:

     Advantages:

* It can parse the output of trial and provide summary reports that enumerate the problems with a build.
* It can build specified branches, and along with force-builds.py it provides a reasonably nice interface to both submitting and viewing the results on a particular branch.
* "High Watermark" failure reporting allows us to make progress on long-term issues like "number of warnings" and "number of pydoctor errors".
* Builders can be segregated into "supported" and "unsupported", allowing us to have at-a-glance views of both the builders that should be green and the ones we hope will be green eventually.
* Slaves can check source directly out of version control.
* It's very easy for third parties to do the initial setup of a build slave, allowing people to contribute hardware with relatively little friction.


      Disadvantages:

* The connection between BuildBot slaves and the master is somewhat unreliable.
* The master itself is often non-responsive, losing its IRC connection and taking many minutes to respond to web status requests.
* Tricky Windows file access issues are not handled gracefully.
* Build logs are lost intermittently for reasons unknown.

* Slaves are provided to Twisted by a number of parties. It is often difficult to get these parties to upgrade software on the slave.
* New master functionality often requires a slave upgrade, due to the implementation approach of putting Python code into the slave package to implement certain operations (eg source checkout behaviors).



#3) TeamCity

     Advantages:

* TeamCity has different installation packages for different operating systems. All the user needs to do is download the correct one and run it.
* The fact that it is based on Java does not hinder TeamCity's ability to support different build environments. TeamCity in fact supports a large number of languages and tools for each of those languages (build runners and test frameworks).

Some of the languages/platforms that are supported include: Ruby, .NET, Java.
* The user can easily compose dependencies between builds by adding snapshot and artifact dependencies, all on the one screen. All output of upstream builds is available to downstream builds. Triggering sets off the entire build chain and supports re-running of the portions of the chain that failed.
* The user interface of TeamCity is clear, well thought out and the dashboard is highly customizable.
* Seems to be the best choice for .NET applications, but to be honest: if you stray from the default settings you will be in a lot of pain most of the time.
* Well documented
* TeamCity offers well defined APIs for extending, as well as a REST interface.