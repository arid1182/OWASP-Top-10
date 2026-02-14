Verify: Injection
=================

Objectives
----------

1.  Discuss alternative ways that injection vulnerabilities can occur

2.  Outline a framework of thinking to prevent injection attacks

Outline
-------

-   Quick review of the changes

-   Demonstrate that the fix no longer allows the injection attack

-   Enumerate other ways that Injection attacks can occur

    -   https://owasp.org/Top10/A03\_2021-Injection/\#description

Prevention Framework
--------------------

-   Utilize a safe API: SQL and any dynamic, templated view of user
    > input

-   Utilize server-side validation and escaping

-   Utilize escaping mechanisms for dynamically generated queries or
    > outputs

-   Use LIMIT and other SQL controls to minimize exposure as an
    > additional prevention

Prevention Self-assessment:
---------------------------

-   Is this data from user inputs?

-   Have I escaped these inputs?

-   Have I validated these inputs?

-   Am I using the "safe" (autoescaping) APIs of the library?
