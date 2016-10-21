### Project Management
#### Setup Git
[Reference](https://help.github.com/articles/set-up-git/) from github help.

#### Branches
Currently, the project has two branches: `master` and `hive-connector`. `master` is mainly used for **merging** and **releasing**. Other branches will merge into `master` once done.

Namely, we'd better not develop directly on `master`, instead, create a new branch for each sub-project, and merge into `master` constantly.

Branch `hive-connector` is already created for [Hive Connector](https://github.com/dbiir/RealTimeAnalysis/milestone/1) sub project.

#### Pull and Push
A good [tutorial](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000) for us.

#### Issues
To make the best use of issues, we'd better set up them to be solved within a week.

### Development Environment
#### IDE
Recommended IDE is [Intellij IDEA](https://www.jetbrains.com/idea/).
#### Build Manager
[Maven](https://maven.apache.org) is used as build manager tool in this project. Recommended version is `3.0.5` and above.
#### Language
Java is the main development language. And `java 1.8.0_x` is a must.