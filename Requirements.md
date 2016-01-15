= Introduction =

Requirements are short statements describing the tasks that the system will perform, representing the curtomer's need. Requirements need to be explicitly stated and documented: they usually form the a **contract** between the client and the engineering team.
They must focus on the customer's problem. They must be brief, concise, fact-based. Details are then elaborated in the use cases and scenarios.

We distinguish functional and non-functional requirements:
* functional: what the system must do
* non-functional: constraints on how this can be done, e.g. how fast, how reliably, etc.

= Purpose of Requirements = 
They serve for communication and agreement between the stakeholders.
The stakeholders and their interests include:
*Customers: to express their needs
*Managers: will use the requirements to estimate development effort and cost
*Developers: need to know what system they must build
*Test Engineers: need to design tests to validte that system performs as expected
*Maintenance engineers: will use the document as basis to understand the system, maintain it (i.e. fix it and make it evolve to meet future needs).

= Concepts = 

== Types of Engineering ==
*3 types of engineering:
**Greenfield engineering: starting from scratch
**Re-engineering: have an existing system that we are changing: requirements may include some existing implementation
**Interface Engineering: Adding components to a system, to serve new markets, new technologies, etc. Strong interoperability constraints.

We will focus on functional requirements defined through narratives (scenarios and use cases). They are not the only possible ways of expressing requirements.

== Qualities of Requirements == 

*Clear, unambiguous, understandable : there may be a trade-off between formalism and understandability: "plain" language is easier to understand but is more ambiguous.
*Realistic (achievable)
*Correspond to real needs
*Verifiable: as the requirements serve as a kind of contract between the stakeholders, it is important that it can be unequivocally demonstrated whether a system fulfills each of its requirements.
*Consistency: this may not be immediately clear until all the details are outlined where we can see some things contradicting each other
*Prioritized: Not all requirements are equally important: for example, for a radiation machine (recall the [[Therac case|Software Engineering Failures]]) the safety of the patient is certainly more important than the usability of the operator interface.

