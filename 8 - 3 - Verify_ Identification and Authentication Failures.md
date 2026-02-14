Verify: Identification and Authentication Failures
==================================================

Objectives
----------

1.  Discuss alternative ways that identification and authentication
    > failures can manifest

2.  Outline a framework of thinking to prevent issues with
    > identification and authentication failures

Outline
-------

-   Review the exploit that was utilized to gain access

-   Demonstrate that the exploit no longer works after the fix

-   Enumerate the other manifestations of **Identification and
    > Authentication Failures** (source:
    > [[https://owasp.org/Top10/A07\_2021-Identification\_and\_Authentication\_Failures/]{.underline}](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/))

    -   Automated attacks are permitted, including brute force

    -   Default credentials are utilized

    -   Poor credential recovery flows are used

    -   Plain-text passwords

    -   Exposed sessions

    -   Multi-factor authentication is missing/poorly implemented

    -   Sessions never expire

Prevention Framework:
---------------------

-   Implement MFA

-   Do not use default credentials

-   Enforce secure password policies

-   Harden pathways against enumeration

-   Rate-limit authentication attempts

-   Utilize logging and monitoring.

Prevention Self-assessment:
---------------------------

-   How long should this session last?

-   Am I using default credentials?

-   Am I enforcing MFA?

-   Am I logging and rate-limiting attempts to authenticate?

-   Have I hardened the authentication pathways?
