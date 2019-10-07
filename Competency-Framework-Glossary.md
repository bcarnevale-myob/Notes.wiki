**Domain Driven Design (DDD):**

**Architectural Patterns:**
  * Service Oriented (SOA)
  * Microservices
  * Asynchronous
  * Event Sourced
  * Serverless

**Hexagonal (Ports & Adapters) & Layered Architectures:**

**Service Level Objectives (SLO), Non-Functional Requirements:**

**CAP Theorem:**

**Evolutionary Architecture:**

**Persistence Technologies (SQL, NoSQL, Distributed, Eventually Consistent):**

**Documentation Approaches, C:**

**Emmergent Design:**

**Design Patterns:**

**Unix Philosophy:**

**Multiple Paradigms:**

**Behaviour Driven Development:**

**Performance optimisation:**

**Security Techniques:**

**Reactive Programming:**

**Contract Based Testing:**

**Service Virtualisation:**

**Performance Testing:**

**Security Testing/Pen Testing:**

**12 Factor Principles:**

**Infrastructure as code:**

**MTTF/MTBF:**

**Back up and Restoration:**

**SLO:**

**Security:**

**Delivery:**

**Trunk Based Development:**
Where developers collaborate on code in a single branch called ‘trunk’. Best done with short-lived feature branches. It assists with adopting Continuous Integration. This is different to the GitHub Flow Branching Model.

**Sys Prep:**

**Defensive Programming:**

**Lazy:**
A placeholder. Will only store the value the first time it is called. That value will not change.

Use Lazy when:
  1. Something is large
  2. Something is complex
  3. Something has a high chance of changing frequently and you want to use the same version throughout the program

**Byte Order Mark (BMO):**
A Unicode character with zero-width non-breaking space, used to signal something to a program reading it.
Can use 'hexdump <Filename>' to check its existence. If the first three hexadecimals are EF BB BF, that is a BOM.

**Fixture v Mock:**

**try/finally v using:**
Use using when wrapping a class that has a Dispose() method (a clean up).

**STAThread:**

**Regression Test:**
Testing already executed test cases to ensure existing functionalities are still working as intended. It is done to make sure new code changes have no side effects.

Used when:
- There is a change in requirements and code is modified
- New feature is added
- Defect fixing
- Performance issue fix

**Deferred Execution:**
[For Linq queries] The evaluation of an expression is delayed until its realised value is actually required(won't run until you want the result).

**Multi Tenant:**
Many to one database

**Single Tenant:**
One to one database

**Barrier:**
Participant

**Mutex:**
Mutual exclusion object. An object that is created to allow multiple program thread to take turns using the same resource (for example, access to a file).

Think of it as, you are in a group and you are only allowed to speak if you are holding the talking stick. You can indicate you want the talking stick but have to wait until you have it to speak. This is essentially how mutex works, the talking stick is Mutex and the people are the threads.

**awk:**

**Elastic IP:**
Associated with your AWS account. It is a static IPv4 address. You have the ability to remap the address to another instance.

Elastic IP addresses need to be allocated to your account, they then can be associated with an instance or primary network interface.

**CloudFormation Stack:**
Collection of AWS resources in one single unit. This could include a web server, a database and networking rules.

**SDK v Runtime:**
SDK (Software Development Kit) is a set of libraries needed to make developing a .NET Core application easier such as the CLI and a compiler. Is the requirements needed to build the software against the runtime

Runtime is the virtual machine that hosts and runs the application and abstracts all the interaction with the base operating system. It is the necessities to run the program.

**DLL:**
Dynamic Link Library. 

A file containing a library of functions and other information that can be accessed by a Windows program (ie. a file that contains instructions that other programs can call upon to do certain things). This way, multiple programs can share the abilities programmed into a single file, and even do so simultaneously.

The data is only put to use in a program when the program actively calls for it instead of having the data always be available in memory.

**Big O Notation:**
Used to describe the performance or complexity of an algorithm (ie. how fast a function is growing).

Constant => O(1)

Linear => O(n)

Quadractic => O(n^2)

**RDP:**
Remote Desktop Protocol. Provides the user with a graphical user interface (GUI) to connect to another computer over the internet. The user must employ RDP software and the other computer must run RDP server software.

**IP Whitelisting:**
A list of trusted IP addresses that you allow to use your domain.

**KMS:**
AWS Key Management System. Easy way to manage encryption keys for AWS products. You can use their default key or create your own.

**Sysprep:**
Microsofts System Preparation Tool. Used to duplicate an established Windows image across a large number of identical PC's.

**Immutable Deployment:**
The staging environment, once ready for production does not change. A way to reduce inconsistency in the infrastructure. 

**AWS Automation Document:**
A Systems Manager document of type 'Automation'. Steps consisting of actions which determine inputs, behaviour and outputs. These actions are performed on your managed instances. It runs sequentially. 

**Parameterised Testing:**
Executing the same test over and over using different input values.

**Creational Patterns:**

**Structural Design Patterns:**

**Behavioural Patterns:**

**Publish-subscribe pattern:**
The publisher sends a message but it is not programmed to send directly to receivers, it does not care if the message has no receivers. The subscribers are the receivers. They express interest in a class of messages to listen out for and be notified when a message is sent.

**SNS Topic:**

**Decorator:**
Behaviour added to an individual object (it essentially is padding to an object). It allows for functionality to be divided between classes with unique areas of concern (Single Responsibility Principle). 

You have an object that implements Interface A. A decorator will also implement Interface A but add the extra functionality you may need, for example logging. The decorator will take the object into the constructor. That way, the original object you need will be created as intended and then the extra functionality will occur. When you want the object to get called, you call the decorator.

**Single Responsibility Principle:**
Every module, class or function should have responsibility over a single part of the functionality of the software.

**Semantic Type Checking:**

**Breadth First:**

**Sealed (C#):**
The class cannot be inherited

**Thread-safe:**
Only manipulates shared-data structures. It ensures all threads behave as intended without unintended interaction

**Volatile (C#):**
Using this keyword ensures that you always get the most up-to-date version of the object stored in memory. When a volatile method is updated, it will make a change in the cache of the executing thread as well as flush the cache to the main memory. Local variables cannot be volatile.

**Incidental Duplication:**
Code that looks the same but represents different behaviours, knowledge or system concepts (the same syntax doesn't mean the same behaviour and knowledge).

**Postel's Law (ie. Robustness Principle):**
Be liberal in what you accept and conservative in what you send. 

API's should have very strict standards on what data it sends to clients and be very tolerant of what you get back.

**Lateinit:**