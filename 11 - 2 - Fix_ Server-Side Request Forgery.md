Fix: Server-side Request Forgery
================================

Objectives
----------

1.  Identify the issue that leads to the server-side request forgery
    > exploit

2.  Demonstrate fixing the exploit using a common remediation technique

Outline
-------

-   Explore the code that allows for server-side request forgery attack

-   Discuss why this code is an example of server-side request forgery

-   Discuss the rationale of why the code exists:

    -   Older codebase

    -   Junior developers

    -   No established policies on appropriate sensitive data handling

-   Discuss a more secure design

-   Demonstrate altering the application to retrieve the same
    > information while reducing attack
