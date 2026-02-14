Verify: Security Logging and Monitoring Failures
================================================

Objectives
----------

1.  Discuss alternative ways that security logging and monitoring
    > failures can manifest

2.  Outline a framework of thinking to prevent issues with security
    > logging and monitoring failures

Outline
-------

-   Review the exploit that was utilized to gain access

-   Demonstrate that the exploit no longer works after the fix

-   Enumerate the other manifestations of **Security Logging and
    > Monitoring Failures** (source:
    > https://owasp.org/Top10/A09\_2021-Security\_Logging\_and\_Monitoring\_Failures/)

    -   Auditable events are not logged

    -   Warning and error messages are meaningful

    -   Monitoring systems are not utilized

    -   Logs are stored locally

    -   No alerts are created for suspicious activity.

Prevention Framework:
---------------------

-   Ensure all auditable events (logins, authorization, validation, etc)
    > are logs

-   Utilize common log formats for ingestion into monitoring solutions

-   Encode logs appropriately to prevent injection attacks at the
    > logging layer

-   Develop a response plan and review it regularly

-   Utilize a monitoring solution for identifying suspicious activity

Prevention Self-assessment:
---------------------------

-   Am I logging appropriately?

-   Is this log format usable by other automated systems?

-   What do I do if something is identified as a suspicious activity?

-   Does this system alert us of suspicious activity?
