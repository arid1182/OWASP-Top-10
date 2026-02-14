Verify: Broken Access Control
=============================

Objectives
----------

1.  Discuss alternative ways that broken access control can manifest.

2.  Outline a framework of thinking to prevent issues with broken access
    > control.

Overview:
---------

-   Review the exploit that was utilized to gain access

-   Demonstrate that the exploit no longer works after the fix

-   Enumerate the other manifestations of **Broken Access Control**
    > (source:
    > https://owasp.org/Top10/A01\_2021-Broken\_Access\_Control/)

    -   Violation of the principle of least privilege or deny by
        > default, where access should only be granted for particular
        > capabilities, roles, or users, but is available to anyone.

    -   Bypassing access control checks by modifying the URL (parameter
        > tampering or force browsing), internal application state, or
        > the HTML page, or by using an attack tool modifying API
        > requests.

    -   Permitting viewing or editing someone else\'s account, by
        > providing its unique identifier (insecure direct object
        > references)

    -   Accessing API with missing access controls for POST, PUT and
        > DELETE.

    -   Elevation of privilege. Acting as a user without being logged in
        > or acting as an admin when logged in as a user.

    -   Metadata manipulation, such as replaying or tampering with a
        > JSON Web Token (JWT) access control token, or a cookie or
        > hidden field manipulated to elevate privileges or abuse JWT
        > invalidation.

    -   CORS misconfiguration allows API access from
        > unauthorized/untrusted origins.

    -   Force browsing to authenticated pages as an unauthenticated user
        > or to privileged pages as a standard user.

-   Utilize the aforementioned manifestations to create a Prevention
    > Framework

Prevention Framework:
---------------------

-   Deny by default, add exceptions unless public

-   Implement access control and reuse through the application

-   Enforce data ownership restrictions and control

-   Enforce business limitations through the domain model

-   Webroot directories are minimal; do not include nonpublic files and
    > prevent directory listing

-   Utilize logging and alerts to track resource access

-   Enforce session creation and revocation on the server. Validate
    > session identifiers to protect against tampering

Prevention Self-assessment:
---------------------------

-   Should this resource be public?

-   Am I reimplementing access control capability?

-   Who/what should be able to interact with this application data?

-   Do I need to protect against data tampering?

-   What should I log for tracking access?

-   Does access to this resource coincide with the business use?
