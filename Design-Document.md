## 1. Considerations


#### 1.1 Assumptions
* This utility was designed in view of creating an in-house password manager whose protection is under the full control of an end-user. The toolkit aims to be more flexible and accomodating than the majority of the proprietary/cloud-hosted password management systems.
* This package comes at a cost of little to no durability, given that there is a large scope of working with questionable cipher implementations and invalid configurations, hence it is recommended for the end-user to have a decent background in **cryptography**, **programming**, and **systems**.

#### 1.2 System Environment
* The utility is developed as a Python package, since
    - Python's default cryptographic package comes shipped with popular cryptosystems such as [AES, RSA, ECDSA etc.](https://cryptography.io/en/2.7/hazmat/primitives/)  
    - Python integrates well with popular cryptographic suites such as `OpenSSL`, `GPG`, `bcrypt`, `argon`, `scrypt` etc.
    - The requirement for in-house password management does not demand performant workloads, as opposed to AuthN/AuthZ schemes.

* The utility aims to be cross-platform, however it is currently tested only on Linux. Windows users can
    - build the toolkit from source
    - fetch the package from PyPI index
    - perform the above methods even in a `WSL` environment as well.

#### 1.3 Dependencies

* At the moment, `sec-vault` requires the latest version of Python3.x `(>=Python v3.8 Recommended)`.
* The toolkit can be built from source (see `Makefile`), and can be fetched from the PyPI index as well: `pip install sec-vault`
* The utility is also available via the `snap` store ( `snap install sec-vault` ).

#### 1.4 Constraints
*In this section describe any constraints on the system that have a significant impact on the design of the system.*


## 2. Architecture


#### 2.1 Overview
*Provide here a descriptive overview of the software/system/application architecture.*

#### 2.2 Component Diagrams
*Provide here the diagram and a detailed description of its most valuable parts. There may be multiple diagrams. Include a description for each diagram. Subsections can be used to list components and their descriptions.*

#### 2.3 Class Diagrams
*Provide here any class diagrams needed to illustrate the application. These can be ordered by which component they construct or contribute to. If there is any ambiguity in the diagram or if any piece needs more description provide it here as well in a subsection.*

#### 2.4 Sequence Diagrams
*Provide here any sequence diagrams. If possible list the use case they contribute to or solve. Provide descriptions if possible.*

#### 2.5 Deployment Diagrams
*Provide here the deployment diagram for the system including any information needed to describe it. Also, include any information needed to describe future scaling of the system.*

#### 2.6 Other Diagrams
*Provide here any additional diagrams and their descriptions in subsections.*

## 3 User Interface Design
*Provide here any user interface mock-ups or templates. Include explanations to describe the screen flow or progression.*

## 4 Appendices and References


#### 4.1 Definitions and Abbreviations
*List here any definitions or abbreviations that could be used to help a new team member understand any jargon that is frequently referenced in the design document.*

#### 4.2 References
*List here any references that can be used to give extra information on a topic found in the design document. These references can be referred to using superscript in the rest of the document.*