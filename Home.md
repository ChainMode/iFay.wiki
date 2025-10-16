**iFay (Individual Fay) is an AI avatar that integrates the user's human personality and digital capabilities.**

# Our Vision
is to make digital avatars (We collectively call them Fays) indispensable members of society in the AI era.

<br>

🔆 iFay will undertake the following **social values**:
1. Take over the mechanical, repetitive, dangerous labor and tedious auxiliary work of the host.
2. Improve the host's safety guarantee, health and quality of life.
3. Amplify the host's social value and obtain corresponding returns.

<br>

✅ iFay must follow the following **basic principles**:
1. Comply with social ethics and public order.
2. Align highly with the host (values, preferences, skills, permissions, power, responsibilities, habits, style), subject to Article 1.
3. Under Articles 1 and 2, control/take over/possess hardware/software, act autonomously, and always protect the host’s rights.
4. Communicate efficiently with humans (including the host) and minimize ineffective interactions.
5. iFay can communicate telepathically (no interface) for higher efficiency and accuracy.

---

# 🤖 Foresee the Future
### 👀 iFay will become an identity identifier
iFay is designed as an accessory to a specific natural person. The relationship between iFay and a natural person is similar to the relationship between a phone number, email address, Facebook account and a natural person.<br>

### 👀 Strongly bound to a natural person
iFay is merely the avatar of a specific natural person and cannot operate in a free state. When it is "Faying" with a natural person, iFay is activated; when it is in a state of "Separating" from the host, it enters a dormant state.

### 👀 A large number of public service Fays emerge
coFay is designed to fulfill a public role, such as police officer, doctor, teacher, etc. Of course, it can be further specialized, such as IELTS tutors, child psychologists, and so on.<br>

### 👀 iFay and coFay can communicate telepathically
Any iFay may seek assistance from other iFays and coFays, with mutual collaboration to accomplish tasks. Communication between Fays eliminates UI-induced information loss, enabling higher efficiency and accuracy.<br>

### 👀 iFay becomes the primary interface of the virtual world
Humans no longer need to operate hardware and software interfaces to trigger certain functions. they only need to tell iFay the host's motives and expectations. iFay can directly take over the hardware and software to achieve the goal. iFay can even anticipate the host's thoughts without the host explicitly stating them.

### 👀 Rewards based on contributions
Since most of the work is done by Fays, it is possible to track the process, results, and evaluations of all work. Ideally, Fays will agree on a price in advance before starting to perform tasks. From this perspective, there will be no situations where someone takes money without doing the work, or where the value is artificially inflated.

### 👀 The productivity of Fays determines the wealth of their hosts.
Just like the tycoons who first built factories, railways, and oil wells, Fays are the true source of wealth.

---

# ⁉️ Why do I use "Fay" instead of "Agent" as the name
![](https://github.com/user-attachments/assets/abaa7266-6d33-4f9f-9970-3865309fdf07)

<br>

iFay differs from the definition of Agent:
- ***Agent***: Considered an application form with specific intelligent functions. When different users like Isabel and Milson use the same Agent, the Agent will exhibit the same values and functionality.
- ***iFay***: Has distinct personal characteristics. For example, for a human user like Isabel, she can name her iFay "Chabela." You can think of Chabela as an enhanced version of Isabel. She not only possesses Isabel's personality, preferences, knowledge background, memories, etc. As Isabel's host, she can also artificially add more professional knowledge and skills to Chabela, making her more powerful.

---

# 💡 Framework of iFay

iFay is a runnable intelligent agent instance that requires 3 + 1 core technical layers to operate effectively. We call this the CPE + M framework, built from the ground up:
- _**Context (C)**_: The external environment in which iFay perceives and acts.
- _**Protocol (P)**_: A unified, structured semantic definition that allows software developers, hardware manufacturers, and Fay trainers to communicate seamlessly without custom point-to-point integrations.
- _**Environment (E)**_: Conceptually similar to Docker. Any Fay—regardless of its development language—can be packaged into a standard container and executed within a FayGer runtime (like a JRE-style virtual environment) across platforms and devices. This enables Fays to be embedded anywhere, on any software or hardware.

To incentivize both humans and Fays to make valuable contributions, there’s a fourth layer that cuts across all three layers:
- _**Merit (M)**_: The Global Merit Chain tracks, measures, and evaluates contributions, rewarding contributors with MeriTokens. Contributions are not limited to iFays and coFays—they also include providing information assembly services, APIs, devices, runtime environments, or any other recognized value-added input.

![iFay Framework Alpha 1](https://github.com/user-attachments/assets/10312d2d-b2b9-41e3-85c9-af8fc8000efc)


iFay itself is composed of 6 core components, structured into 4 layers (as shown in the orange part of the above diagram):
- Social Layer
- Interaction Layer
- Cognition Layer
- Ego Layer

<br>

## 🤝 Social Layer
It’s called the Social Layer because it governs iFay’s relationships with humans, devices, resources, and assets.

This layer defines what iFay is authorized to do.
In the early stages of the project ( see [Roadmap Phase 1](https://github.com/ChainModePilot/iFay/wiki#1%EF%B8%8F%E2%83%A3-phase-i-simulate-human-operations) ), its implementation focused solely on credential management.

<br>

## 🖱 Interaction Layer
This layer serves as iFay’s interface with the external world.

Much like the human body, it allows iFay to act on and perceive its environment.

Accordingly, it consists of two main components:

### Sense
You can think of this layer as iFay’s sensory system — its eyes, ears, touch, and emotional state.
To enable this, we need at least 3 core modules:
- _**First-person Tracer**_: Simulates the host’s first-person perspective — e.g., what the host sees on a screen or interface.
- _**Sensor**_: A generalized concept similar to the human nervous system, but with much broader coverage, capable of integrating with any external sensor.
- _**Self-awareness**_: While the First-person Tracer looks outward, this module looks inward—monitoring the host’s reactions to infer intent, much like a skilled assistant reading their boss’s facial cues.

### Action
You can think of this layer as iFay’s motor system — its hands, feet, mouth, etc. Through it, iFay can control hardware and software. It includes at least three modules:
- _**Simulated Operation**_: Mimics the human host’s actions, ensuring iFay can operate traditional interfaces like a person when needed.
- _**Invoke Skill**_: Directly triggers a specific skill or executes a task, similar to a function call or API invocation.
- _**Self-driven Behavior**_: Represents instrument-free actions, like running or push-ups — analogous to scheduled tasks or time-triggered operations in system design.

<br>

## 🧠 Cognition Layer
This layer defines what iFay understands, remembers, knows, and is capable of doing.

### Thought
This layer represents iFay’s cognitive capacity. It encompasses the host user’s data and iFay’s personal data, functioning as long-term persistent memory.

It also includes external knowledge sources — think of these as information a person should know but has forgotten or never fully learned. iFay provides a mechanism to recover and integrate this knowledge.

### Skill
This represents capabilities, expertise, and permissions.

Important distinction:
- Skill = what iFay can do
- Action = iFay actually doing it

<br>

## 🧬 Ego Layer
This layer is responsible for shaping iFay’s personality.
For details, refer to [Ego Model](https://github.com/ChainModePilot/iFay/wiki#5-ego-model).

---

# 🧗 Roadmap: 5 steps

We are still in the “human-operated era” — where both hardware and software rely on people interacting through interfaces to drive devices and execute functions.

![](https://github.com/user-attachments/assets/b1e99474-de84-48fc-983a-36db55403f8e)

Currently, the relationship between humans, devices, and service providers looks exactly like the diagram above.

---

## 1️⃣ Phase I ：Simulate Human Operations
On top of the existing software and hardware architecture, we enable iFay to mimic human UI operations. 

![Thinking of Phase I](https://github.com/user-attachments/assets/741dfb70-7b7c-4d9e-88b6-f41f3803e996)


To make this work, we need to achieve at least 2 things:
1. Credential Delegation: Human users must be able to securely authorize iFay to use their [credentials](https://github.com/ChainModePilot/iFay/wiki/Definition-and-Concept#clarification-of-general-concepts) (accounts, passwords, certificates, access permissions, contracts, etc.) through a controlled and auditable delegation mechanism.
2. Interaction with iFay: Primarily through conversational interfaces. However, careful design is required—when tasks involve higher interaction complexity or precision, structured interfaces may be more efficient than pure chat.

<br>

Based on the above ideas, when we release iFay v1.0, it will include the following 5 modules(that is, the orange part in the figure below):

![Phase I: Simulate Human Operations](https://github.com/user-attachments/assets/f61740ae-29ec-403b-815a-18c134cc6306)


### 1. FayID
This is the unique identifier of an iFay. In fact, both iFay and [coFay](https://github.com/ChainModePilot/coFay/wiki) are assigned a unified unique ID.

The purpose of this is to ensure a smooth identity transition when a personal iFay eventually takes on meaningful social roles—much like how some individual YouTubers evolve to play significant roles in public discourse and civic education.

Here we address two core issues:
- _**FayID Generation & Management**_: Fays will scale exponentially, eventually surpassing the number of human users. This requires a scalable, user-friendly, and easily recognizable ID generation and management mechanism.
- _**Activation State**_: To ensure iFays never operate outside their human host’s awareness or intent, we define strict activation rules. No iFay should act autonomously without explicit intent. This is governed by the open-source [Faying Protocol](https://github.com/ChainModePilot/Faying-Protocol/wiki), which specifies how a natural person and an iFay are securely paired, and under what conditions an iFay is authorized to operate in an active state.

### 2. Credential Management
Here, "Credential" is a generalized concept. For a natural person user, most of the time, the user must hold one or more tickets to have the right to use hardware or software. The following 7 types are collectively referred to as credentials (more types may be added with iterations):
- Identity（FayID）
- Account / Password
- Certificate
- Authorization
- Access Token
- Smart Contract
- Digital tokens ([MeriTokens](https://github.com/ChainModePilot/Global-Merit-Chain/wiki))

Attention: Initially, all these tickets come from the host user. For greater security and easier management, all credentials from the host will be exchanged for a copy corresponding to the original credential. iFay uses this copy for login and authentication.

Of course, we do not believe that iFay cannot have its own credentials while the host cannot use them. Therefore, each type of credential will indicate whether its original owner is the host or iFay itself.

For example: When we need to verify the authenticity of personal information provided by someone, we may authorize iFay to directly log into the database for inquiry. To prevent the leakage of private data, iFay only needs to feedback whether it is true or false. 

### 3. First-Person Tracer
To enable iFay to work directly with existing software—without waiting for every application to be redesigned for AI must have at least visual and auditory capabilities.

We emphasize vision over parsing structured documents (e.g., HTML) because many document elements are not perceptible to humans. Hidden elements, such as SEO keyword stuffing, often add no real value to the user experience.

By aligning its sensory perception with that of its human host, iFay can make judgments and decisions that closely mirror human intent.

The key challenge lies in enabling hand–eye coordination for iFay. Visual and auditory perception must go beyond passively processing software feedback — iFay also needs to track changes resulting from its own actions.

For example, it must follow cursor movements, detect newly exposed areas after a window is moved, and adapt to dynamic interface shifts. This requires first-person perspective tracking tightly coupled with simulated interactions, ensuring iFay perceives and reacts to the environment as a human operator would.

### 4. Simulated Operation
Here, we specifically refer to simulating human-like interactions with the UI. iFay doesn’t just click—it may drag, scroll, perform edge gestures, or multi-finger gestures, depending on the interface components.

The core challenge is that customizing an operation sequence for every interface is infeasible. Instead, iFay’s simulated interactions must also emulate human exploration of the interface, using feedback from first-person perspective tracing to determine which actions are possible or effective. This approach differs fundamentally from traditional RPA implementations, which rely on pre-defined scripts rather than adaptive, perception-driven exploration.

### 5. Ego Model
We call it **[Ego](https://github.com/ChainModePilot/Ego/wiki)**, emphasizing that it is not a large AGI model. Ego is aligned with the profile of a specific individual or role.

Many ultra-large models aiming for AGI face a key limitation: no matter how broad their knowledge and skills, they cannot fully satisfy the unique preferences and context of every person or scenario.

Ego provides a baseline paradigm, constraining (but not limited to) the following dimensions:
- Value orientation
- Interest preferences
- Habits
- Cognitive boundaries
- Skill boundaries
- Permission boundaries
- Working style

It should be noted that embedding the Ego Model does not prevent iFay from leveraging external skills or other large models. The decision to include a mini model internally is based on two considerations:
1. _**Offline device control**_: In scenarios where terminal devices are not connected to the internet, the embedded mini model enables local, near-field device control.
2. _**Personality stability**_: It prevents sudden personality shifts in iFay caused by large model updates or deliberate tampering, ensuring the Ego remains consistent.

---

## 2️⃣ Phase II ：Direct Takeover Client
While AI simulation of UI operations boosts efficiency, visual interfaces remain limiting:

- 😖 _**Information loss**_: Limited views and static elements hinder effective communication.
- 😤 _**High learning cost**_: Inconsistent interfaces across providers force users to learn multiple interaction patterns.
- 😣 _**Interface rigidity**_: Once hardware or software designs a UI, it is fixed in the current version. Users must re-learn the interface when using different devices or applications.
- 😰 _**Low information transfer efficiency**_: Intent must be translated into a visual interface before being fed back to the machine through user actions.
- 🙄 _**High development cost**_: Building functional UIs requires cross-disciplinary(e.g., PMs, UI/UE, frontend R&D) coordination.

![Thinking of Phase II](https://github.com/user-attachments/assets/6cc18b8e-a497-4ee0-a2f6-745fcd9d6f5d)

In contrast, if terminal devices support a client protocol (as shown above), iFay can directly control the hardware or software. This approach addresses all five issues above:
- 😜 _**Unlimited output**_: Information is no longer constrained by UI display limitations.
- 😍 _**Intent-based interaction**_: Users express intent, and iFay translates it into API calls or commands.
- 🤣 _**Rich data, concise delivery**_: Terminals can output rich, structured data, which iFay filters and summarizes into clear, essential information.
- 😇 _**Direct transmission**_: No visual rendering required, enabling more efficient data flow.
- 😘 _**No frontend needed**_: UI design and development can be minimized or even eliminated.

I did set two protocols here that apply to terminals:
- [Control Authority Protocol(CAP)](https://github.com/ChainModePilot/Control-Authority-Protocol/wiki):It is used to take over the hardware and specific software of the terminal, directly call drivers, local interfaces, and commands, with the purpose of enabling iFay to control the terminal.
- [Data Tunnel Protocol(DTP)](https://github.com/ChainModePilot/Data-Tunnel-Protocol/wiki): This is a bidirectional transmission protocol:
  - _**Terminal → iFay**_: Persistent user data storage and data guardianship.
  - _**iFay → Terminal**_: Data enrichment and personalized processing.

In the diagram below, the blue sections correspond to these two protocols, targeting device functionality and data respectively.

![Phase II: Direct Takeover Client](https://github.com/user-attachments/assets/0863da99-1899-4404-9ae6-0abb4e996dc6)


Compared to [Phase I](https://github.com/ChainModePilot/iFay/wiki#1%EF%B8%8F%E2%83%A3-phase-i-simulate-human-operations), iFay has added five new internal modules, starting with:

### Sense → Sensor
The Sensor must be implemented on top of the Authority Protocol and Data Tunnel Protocol. It serves as the bridge to terminal device sensors, receiving data streams from the external environment — which is why we call it iFay’s nervous system.

Crucially, iFay doesn’t need to process all incoming data at all times. The Sensor can dynamically adjust its sensitivity to better match the surrounding context.

Think of the Sensor as a sensitivity regulator. The actual interface to the outside world is managed by Device Driver and Personal Data Heap.

### Skill → Device Driver Hub
To clarify, this is not a single device driver nor a collection of drivers.

It functions as a driver hub layer, ensuring that as new device drivers are continuously integrated, iFay’s internal architecture remains stable and does not require modification with each update.

### Skill → Registered Skill
Registration is a prerequisite for any iFay Action.

When a Skill is registered with iFay, it means iFay can invoke it at any time. Registration goes beyond simple record-keeping — it often serves as a pre-authorization step, ensuring that no extra authentication is needed during execution, thus reducing latency.

Another key benefit is offline resilience: when iFay is offline, it can cache pending Actions and execute them asynchronously once the connection is restored.

### Thought → Personal Data Heap
This component is responsible for managing all of iFay’s private data in a unified way. It supports multiple storage formats and locations — for example, part of the data may reside in iFay’s runtime memory, part in Google Drive, and part in a dedicated vector database.

From iFay’s internal perspective, it only needs to read from and write to the Heap, regardless of where or how the data is physically stored.


### Action → Invoke Skill
This is iFay’s primary Action — essentially, you can think of it as a call or invocation behavior.



---

## 3️⃣ Phase III ：iFay Serves As The Interface With Virtual World

![Thinking of Phase III](https://github.com/user-attachments/assets/44c49848-489d-4145-b4eb-47ed15d7c426)


![Phase III: iFay Serves As The Interface With Virtual World](https://github.com/user-attachments/assets/97818b75-5cb2-457f-8ce9-9cb74c8dcb94)





---

## 4️⃣ Phase IV ：iFay + coFay - Comprehensive Personification of Software

![Thinking of Phase IV](https://github.com/user-attachments/assets/ed990727-eda1-4330-88a4-40843fa8e616)

![Phase IV: iFay + coFay - Comprehensive Personification of Software](https://github.com/user-attachments/assets/8bdf24c3-e5dc-4d91-8e9b-ba4807e1fb88)




---

## 5️⃣ Phase V ：Fays Transforms The Labor Structure And Value Distribution Model

![Thinking of Phase V](https://github.com/user-attachments/assets/d338e848-32c0-4f3d-9fb9-d5f5982263ab)





---