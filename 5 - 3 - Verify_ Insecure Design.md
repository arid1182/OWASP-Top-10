Verify: Insecure Design
=======================

Objectives
----------

1.  Discuss alternative ways that insecure design can manifest

2.  Outline a framework of thinking to prevent issues with insecure
    > design

Outline
-------

-   Review the exploit that was utilized

-   Demonstrate that the exploit no longer works after the fix

-   Enumerate the other manifestations of **Insecure Design** (source:
    > [[https://owasp.org/Top10/A04\_2021-Insecure\_Design/]{.underline}](https://owasp.org/Top10/A04_2021-Insecure_Design/))

    -   Broad category that can encapsulate many issues

    -   Difference between design and implementation is design can be
        > secure while implementation can still be insecure

    -   Utilize appropriate information gather and software development
        > lifecycle to keep applications secure

Prevention Framework:
---------------------

-   Incorporate Application Security during the development lifecycle

-   Utilize battle-tested design patterns and libraries/packages

-   Utilize threat-modeling for critical areas

-   Include security-based requirements during product development

-   Write unit tests/integration tests that validate software with
    > inclusion of security testing protocols

-   Segregate layers of your application (network, storage, compute,
    > etc.)

Prevention Self-assessment:
---------------------------

-   Did I include an application security viewpoint in this design?

-   Am I reimplementing a feature from scratch instead of utilizing a
    > secure, well-tested pattern/library?

-   Should security be part of this product feature?

-   Am I testing with a security mindset?

-   Does this application require segmentation? If so, where?
