Verify: Security Misconfiguration
=================================

Objectives
----------

1.  Discuss alternative ways that security misconfiguration can manifest

2.  Outline a framework of thinking to prevent issues with security
    > misconfiguration

Outline
-------

-   Review the exploit that was utilized to gain access

-   Demonstrate that the exploit no longer works after the fix

-   Enumerate the other manifestations of **Security Misconfiguration**
    > (source:
    > https://owasp.org/Top10/A05\_2021-Security\_Misconfiguration/)

    -   Missing appropriate security hardening across any part of the
        > application stack or improperly configured permissions on
        > cloud services.

    -   Unnecessary features are enabled or installed (e.g., unnecessary
        > ports, services, pages, accounts, or privileges).

    -   Default accounts and their passwords are still enabled and
        > unchanged.

    -   Error handling reveals stack traces or other overly informative
        > error messages to users.

    -   For upgraded systems, the latest security features are disabled
        > or not configured securely.

    -   The security settings in the application servers, application
        > frameworks (e.g., Struts, Spring, ASP.NET), libraries,
        > databases, etc., are not set to secure values.

    -   The server does not send security headers or directives, or they
        > are not set to secure values.

    -   The software is out of date or vulnerable (see
        > A06:2021-Vulnerable and Outdated Components).

Prevention Framework:
---------------------

-   Implement a repeatable hardening process

-   Minimize features including frameworks, components, documentation,
    > and samples

-   Security review

-   Segment the application architecture and review the
    > configuration/security settings

-   Utilize security headers

-   Automated scanning and assessment

Prevention Self-assessment:
---------------------------

-   Am I hardening this application environment?

-   Have I installed more things than I need?

-   Has someone reviewed this application configuration?

-   What are the appropriate headers to send? (If a web application)

-   Have I submitted this for security scanning before production?
