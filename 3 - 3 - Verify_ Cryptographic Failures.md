Verify: Cryptographic Failures
==============================

Objectives
----------

1.  Discuss alternative ways that cryptographic failures can manifest.

2.  Outline a framework of thinking to aid in the prevention of
    > cryptographic failures.

Outline
-------

-   Quick review of the changes

-   Demonstrate that the change of the hashing algorithm with a salt
    > protects against previous cracking attack

-   Demonstrate that the change still allows for accessing the
    > application

-   Enumerate other ways that Cryptographic Failures can occur

    -   https://owasp.org/Top10/A02\_2021-Cryptographic\_Failures/\#description

Prevention Framework
--------------------

-   Identify sensitive data and encrypt it: in transit and at rest

-   Store sensitive sparingly

-   Policy for evaluating encryption practices and utilizing modern,
    > secure protocols and applications

-   Do not cache sensitive data

-   Use appropriate hashing algorithms for passwords

-   Any randomness is cryptographically secure in regard to sensitive
    > data

-   Use authenticated encryption instead of just encryption.

Prevention Self-assessment:
---------------------------

-   Is this sensitive data?

-   Is this a secure hashing algorithm?

-   Does the "random string" need to be secure or just random?

-   Is this connection encrypted?
