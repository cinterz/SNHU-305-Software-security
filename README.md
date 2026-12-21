
CS 305: Software Security — Artemis Financial Portfolio


Overview

This repository contains my completed security artifact for Artemis Financial, developed during CS 305 (Software Security). It demonstrates my ability to conduct a software vulnerability assessment, refactor Java/Spring Boot application code to mitigate security risks, and implement cryptographic protections.

Project Reflection & Security Assessment


Client Summary & Software Requirements

Artemis Financial is a financial services company that needed to modernize and secure its web application to protect sensitive client data and financial transactions. The company asked me to evaluate its existing Spring Boot application (ssl-server_student) for security vulnerabilities, remediate insecure dependencies and coding flaws, and implement strong encryption and data integrity controls so that communications and stored data remain confidential and tamper-proof.

Strengths, Secure Coding Importance & Business Value

When identifying vulnerabilities, I systematically analyzed both the application's third-party dependencies and its source code to pinpoint outdated libraries, weak cryptographic algorithms, and unencrypted communication channels. Coding securely is essential because vulnerabilities expose user data to interception, manipulation, and unauthorized access. Strong software security adds direct value to a company's overall well-being by protecting customer trust, ensuring regulatory compliance, preventing costly data breaches, and safeguarding the organization's reputation.

Challenges & Helpful Insights in Vulnerability Assessment

The most challenging—and ultimately most helpful—part of the vulnerability assessment was tracing how transitive third-party dependencies introduced known Common Vulnerabilities and Exposures (CVEs) into the project. Learning to interpret vulnerability reports, evaluate severity scores, and determine which dependency versions or configuration changes would resolve the risks without breaking application functionality provided practical experience in real-world risk management.

Increasing Layers of Security & Future Mitigation Strategies

To implement defense-in-depth, I increased layers of security by:
• Transport Layer Security (HTTPS/SSL): Configured a self-signed digital certificate and keystore to enforce encrypted HTTPS communication rather than plaintext HTTP.
• Data Integrity (Cryptographic Hashing): Implemented a SHA-256 checksum verification endpoint so users and systems can verify that data has not been altered in transit.
• Dependency Hardening: Updated vulnerable Maven dependencies to patched, secure versions.
In the future, I would combine automated static application security testing (SAST), software composition analysis (SCA) tools, and threat modeling frameworks (such as STRIDE and OWASP Top 10) to systematically identify vulnerabilities and prioritize mitigation techniques.

Verifying Functionality & Preventing Regressions

To ensure the application remained both functional and secure after refactoring, I built and ran the Spring Boot server locally, tested the REST endpoints over HTTPS in a browser, and verified that valid SHA-256 hash outputs were generated accurately. After making code and dependency changes, I re-ran the automated vulnerability and dependency checks to confirm that all targeted CVEs were resolved and that no new security regressions were introduced.

Helpful Resources, Tools & Coding Practices

Several tools and practices from this course will be valuable in future projects:
• OWASP Dependency-Check (Maven): Automated scanning of project libraries against known vulnerability databases.
• Java Cryptography Architecture (JCA) & Keytool: Generating cryptographic keystores and implementing industry-standard hashing (SHA-256) and TLS configurations.
• Principle of Least Privilege & Secure Defaults: Minimizing exposed endpoints, avoiding hardcoded secrets, and keeping dependencies minimal and up to date.

Highlighting This Work to Future Employers

To demonstrate my security mindset and technical skills to future employers, I would showcase the Artemis Financial Practices for Secure Software Report alongside the refactored ssl-server_student Spring Boot codebase. Together, these artifacts prove that I can not only spot vulnerabilities using industry-standard auditing tools, but also translate security findings into working, production-ready cryptographic implementations.
