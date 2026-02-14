Fix: Cryptographic Failures
===========================

Objectives
----------

1.  Identify the issue within the application that led to the exploit.

2.  Demonstrate changing the hashing algorithm to protect against
    > password cracking.

Outline
-------

-   Explore the code that allows for the weak password list

-   Discuss why this code is an example of cryptographic failure

-   Enumerate alternative hashing algorithms
    > ([[https://docs.python.org/3/library/hashlib.html]{.underline}](https://docs.python.org/3/library/hashlib.html)):

    -   pbkdf2\_hmac

    -   scrypt

    -   bcrypt

-   Discuss the usage of a salt for the password

-   Discuss the rationale of why the code exists:

    -   Older codebase

    -   Junior developers

    -   No established policies on appropriate sensitive data handling

-   Demonstrate updating the User model to include a better hashing
    > algorithm
