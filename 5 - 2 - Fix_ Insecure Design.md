Fix: Insecure Design
====================

Objectives
----------

1.  Identify the issue that leads to the insecure design exploit.

2.  Demonstrate fixing the exploit using a common remediation technique.

Outline
-------

-   Explore the application and determine the reason for why it can be
    > exploited

    -   Reason: rate limiting is not enforce

-   Discuss the rationale for this code existing:

    -   Ease of testing that was leaked into production

    -   Junior developers fulfilling product requirements

    -   Lack of QA testing and pentesting

    -   Lack of knowledge (assuming good intent)

-   Demonstrate:

    -   Implement a rate-limiting
