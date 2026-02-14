Verify: Software and Data Integrity Failures
============================================

Objectives
----------

1.  Discuss alternative ways that software and data integrity failures
    > can manifest

2.  Outline a framework of thinking to prevent issues with software and
    > data integrity failures

Outline
-------

-   Review the exploit that was utilized to gain access

-   Demonstrate that the exploit no longer works after the fix

-   Enumerate the other manifestations of **Software and Data Integrity
    > Failures** (source:
    > [[https://owasp.org/Top10/A08\_2021-Software\_and\_Data\_Integrity\_Failures/]{.underline}](https://owasp.org/Top10/A08_2021-Software_and_Data_Integrity_Failures/))

    -   Occur with auto-update being compromised

    -   Utilizes an untrusted source of data, including users

    -   Infrastructure is open for tampering

        -   CI/CD allowing for packaging of malicious code

Prevention Framework:
---------------------

-   Sign your packages (signing certificate that is securely stored and
    > used for verification)

-   Review package sources

-   Verify that package sources do not contain vulnerabilities

-   Utilize code-reviews

Prevention Self-assessment:
---------------------------

-   Is the source of the data or package trusted?

-   Can I verify the package/data is the original?

-   Have I submitted this for code/security review?
