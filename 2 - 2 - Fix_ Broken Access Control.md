Fix: Broken Access Control
==========================

Objectives
----------

1.  Identify the issue that leads to the broken access control exploit.

2.  Demonstrate fixing the exploit using a common remediation technique.

Outline
-------

-   Explore the application and determine the reason for why it can be
    > exploited

    -   Reason: querystring \`role=admin\` allows access

-   Discuss rationale for this code existing:

    -   Ease of testing that was leaked into production

    -   Junior developers fulfilling product requirements

    -   Lack of QA testing and pentesting

-   Demonstrate:

    -   Removal of the querystring check

    -   Searching through the application for other places where it
        > occurs
