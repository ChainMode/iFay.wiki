Here, "Credential" is a generalized concept. For a natural person user, most of the time, the user must hold one or more tickets to have the right to use hardware or software. The following 7 types are collectively referred to as credentials (more types may be added with iterations):

![Credential Management](https://github.com/user-attachments/assets/438c8285-8499-449c-aaae-fbc88daf8460)

- [Identity (FayID)](https://github.com/ChainModePilot/iFay/wiki/Credentials-Management#identityfayid)
- [Account / Password](https://github.com/ChainModePilot/iFay/wiki/Credentials-Management#account--password)
- [Certificate](https://github.com/ChainModePilot/iFay/wiki/Credentials-Management#certificate)
- [Authorization](https://github.com/ChainModePilot/iFay/wiki/Credentials-Management#authorization)
- [Access Token](https://github.com/ChainModePilot/iFay/wiki/Credentials-Management#access-token)
- [Smart Contract](https://github.com/ChainModePilot/iFay/wiki/Credentials-Management#smart-contract)
- [Digital tokens (MeriTokens)](https://github.com/ChainModePilot/iFay/wiki/Credentials-Management#digital-tokens-meritokens)

<br>

Attention: Initially, all these tickets come from the host user. For greater security and easier management, all credentials from the host will be exchanged for a copy corresponding to the original credential. iFay uses this copy for login and authentication.

Of course, we do not believe that iFay cannot have its own credentials while the host cannot use them. Therefore, each type of credential will indicate whether its original owner is the host or iFay itself.

For example: When we need to verify the authenticity of personal information provided by someone, we may authorize iFay to directly log into the database for inquiry. To prevent the leakage of private data, iFay only needs to feedback whether it is true or false.



# Identity（FayID）
## Definition & Rules of FayID)
FayID is the unique and persistent identifier assigned to each iFay and coFay.
It is designed to be globally unique, human-recognizable, and machine-readable, enabling smooth identity migration when an iFay evolves from a personal assistant to an autonomous social actor.

Key principles:
- Uniqueness: One ID per iFay/coFay.
- Persistence: Once generated, FayID remains constant.
- Traceability: Supports lifecycle tracking and auditing.
- Interoperability: Usable across platforms, services, and devices.


## Relationship Between Human and iFay
The relationship between a human and their iFay is identity-anchored rather than account-bound.
- iFay is an extension of the human identity.
- All actions initiated by iFay are attributed to the corresponding human unless explicitly delegated.
- A human can own multiple iFays representing different roles, contexts, or functions.
- iFay can inherit and maintain identity states to ensure continuity across time and space.


## FayID Usage Scenarios
### Access Control & Authentication
FayID serves as a secure credential for both human-facing and machine-to-machine interactions.

<br>

### Inter-Fay Communication
Used in protocols like Telepathy Protocol to uniquely identify and route meaning between iFays and coFays.

<br>

### Cross-Platform Identity Linking
A single FayID can be used to connect different applications, services, or hardware environments without repeated sign-ups.

<br>

### Reputation & Trust System
Social contribution, skills, and behaviors can be recorded and associated with FayID, forming a trust graph.

<br>

### Role Transition
Supports smooth migration from personal iFay to public/coFay roles, enabling an iFay to act as an autonomous entity in the network.


<br>

# Account / Password


<br>

# Certificate


<br>

# Authorization


<br>

# Access Token


<br>

# Smart Contract


<br>

# Digital tokens ([MeriTokens](https://github.com/ChainModePilot/Global-Merit-Chain/wiki))

