Fix: Identification and Authentication Failures
===============================================

Objectives
----------

1.  Identify the issue that leads to the identification and
    > authentication failures exploit

2.  Demonstrate fixing the exploit using a common remediation technique

Outline
-------

-   Explore the application and determine the reason for why it can be
    > exploited

    -   Reason: easy default username/password combination

-   Discuss rationale for this code existing:

    -   Ease of testing that was leaked into production

    -   Junior developers fulfilling product requirements

    -   Lack of QA testing and pentesting

    -   Sharing credentials for production access

    -   Lack of password complexity policy

-   Demonstrate:

    -   Update password to be more complex

    -   Searching through the application for other places where it
        > occurs
