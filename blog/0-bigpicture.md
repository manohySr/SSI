# Goal

We want to achieve a knowledgeless type of communication. In this context, I mean proving a statement without revealing the information used to prove it.

For example, we could prove that we are over 18 years old without sharing our date of birth, age, or any other personal information.

# Big Picture

I occasionally speak with staff-level engineers, who often say that, when creating something, it is important to consider the big picture. 

Therefore, let us first examine the overall design. Although we do not yet know much about the individual components, we do know what we want to achieve.

![Big-picture architecture diagram](image-2.png)

*Figure: Big picture.*

Based on the diagram, we need the following components:

- **Trusted issuer:** An authority, such as the Malagasy government, that verifies a person's identity and date of birth once. It then issues a digitally signed file containing the verified information.
- **User:** An application that securely stores the signed digital data locally.
- **Cryptographic algorithm:** A process inside the application that uses the private data to generate encrypted or derived proof data. This data can later be used to demonstrate that the user is under or over 18 without revealing the underlying personal information.
- **Verifier:** An entity that verifies the user's age claim, possibly through an application. The verifier should be able to check mathematically whether the proof was generated from data issued by a trusted issuer.

The next step is to identify the appropriate terminology.

