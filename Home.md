Welcome to the FindAStudyBuddy wiki!

#### On this wiki page you can find all the steps we've followed for the software development process as per below.

**USER STORIES, BACKLOG CREATION:** [User Stories](https://github.com/florea-alex/FindAStudyBuddy) which can be also found on the [backlog's Trello page](https://trello.com/b/l1iRcdnq/find-a-study-buddy-board) alongside the general tasks that needed implementation in the project.

**UML:** [Photo]().

**SOURCE CONTROL:** The full project can be found on the [GitHub](https://github.com/florea-alex/FindAStudyBuddy), the branches can be seen on the main page - one for [frontend](https://github.com/florea-alex/FindAStudyBuddy/tree/frontend) and one for [backend](https://github.com/florea-alex/FindAStudyBuddy/tree/master) which were merged on the [main brach](https://github.com/florea-alex/FindAStudyBuddy/tree/main) in the last stages.

**BUILD TOOL USAGE:** For the frontend we have used [the package manager for JavaScript - npm](https://docs.npmjs.com/), as for the backend we have used [proprietary software framework developed by Microsoft - .net version 6](https://dotnet.microsoft.com/en-us/apps/aspnet).

**BUG REPORTING:** Bugs have been reported on the [issues page on GitHub](https://github.com/florea-alex/FindAStudyBuddy/issues) with the follow up solution as a comment. Completed/resolved bugs are now found on the [closed issues page](https://github.com/florea-alex/FindAStudyBuddy/issues?q=is%3Aissue+is%3Aclosed).

**DESIGN PATTERNS:** The FindAStuddyBuddy WebApp uses a Entities-Models-Services-Controllers pattern.
- Entities: represented dealing with the database, the tool that simplified mapping between objects in our software to the tables and columns of the relational database
- Models: represented abstraction layer between the database and the services, the representation of the data being posted to the Controller, the data being worked on in a View
- Services: contained all the interfaces and implementation, also the component that resided on a Web server and provided information and services to other network applications
- Controllers: contained the flow control logic for the application, determined what response to send back to a user when a user makes a browser request

 Aplicațiile Android sunt strâns legate de pattern-ul "Model-View-Controller". În cazul nostru am avut:
Model - Clasa User
View - Layout-ul Aplicației
Control - Activitățile Aplicației



Refactoring, Code Standards: pentru Refactoring: în [acest commit](https://github.com/CristianSimion5/mds-maps/commit/6e3ce7b4d5e83f28381d42f650cf65c11baab5d5) s-a creat o clasă de bază din care au fost extinse regiunile din București. Noua clasă a fost creată pentru că regiunile aveau mult cod comun. Pentru Code Standards am urmat [ghidul de la Google](https://google.github.io/styleguide/javaguide.html) (cu anumite modificări).
Design Patterns: Aplicațiile Android sunt strâns legate de pattern-ul "Model-View-Controller". În cazul nostru am avut:
Model - Clasa User
View - Layout-ul Aplicației
Control - Activitățile Aplicației