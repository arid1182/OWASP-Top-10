Fix: Security Misconfiguration
==============================

Objectives
----------

1.  Identify the issue that led to the security misconfiguration exploit

2.  Demonstrate fixing the exploit using a common remediation technique

Outline
-------

-   Explore the application and determine the reason for why it can be
    > exploited

    -   Reason: DEBUG=true production configuration

-   Discuss rationale for this code existing:

    -   Lack of QA testing and pentesting

    -   Developers making it "easier" to debug in production

-   Demonstrate:

    -   Change the configuration

    -   Discuss production-first defaults

    -   Searching through the application for other places where it
        > occurs

-   
