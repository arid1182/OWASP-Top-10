Fix: Injection
==============

Objectives
----------

1.  Identify the issue that led to the injection exploit.

2.  Demonstrate fixing the exploit using a common remediation technique.

Outline
-------

-   Explore the application and determine the reason for why it can be
    > exploited

    -   Reason: marking user input as safe for "full" rendering

-   Discuss the rationale for this code existing:

    -   Junior developers fulfilling product requirements

    -   Lack of QA testing and pen-testing

-   Demonstrate:

    -   Removal of the full rendering filter in the template

    -   Searching through the application for other places where it
        > occurs
