Verify: Server-side Request Forgery
===================================

Objectives
----------

1.  Discuss alternative ways that server-side request forgery can
    > manifest

2.  Outline a framework of thinking to prevent issues with server-side
    > request forgery

Outline
-------

-   Review the exploit that was utilized to gain access

-   Demonstrate that the exploit no longer works after the fix

-   Enumerate the other manifestations of **Server-side Request
    > Forgery** (source:
    > https://owasp.org/Top10/A10\_2021-Server-Side\_Request\_Forgery\_%28SSRF%29/)

    -   URLs for requests are supplied by a user\'s request

    -   Does not validate the request URL and makes a request to a
        > remote service with the application

    -   Microservices and convenience have proliferated these issues

Prevention Framework:
---------------------

-   Segment resources with networking

-   Deny by default

Prevention Self-assessment:
---------------------------

-   Can this feature make arbitrary requests?

-   Do I allow all requests to any resource by default?
