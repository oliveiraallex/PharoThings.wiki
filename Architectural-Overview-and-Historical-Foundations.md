# Seamless, TelePharo and PharoThings
## Foundations, Components, Infrastructure and Practical Applications
### Architectural Overview and Historical Foundations

---

## Part I — Origins and Motivation

### 1. The Founding Question: Debugging What You Cannot Touch

Seamless did not originate as a standalone middleware project. Its roots are in the doctoral dissertation of **Nikolaos Papoulias** (2013, Université de Lille / Mines de Douai / INRIA Lille), titled *"Remote Debugging and Reflection in Resource Constrained Devices"*, supervised by Stéphane Ducasse, Noury Bouraqadi, Marcus Denker and Luc Fabresse.

The central problem Papoulias investigated is deeply practical: how to debug software on devices that cannot locally host development tools? Such devices may lack the computational power to run an IDE (smartphones), may not have adequate input/output interfaces (mobile robots), or may simply be unreachable for local development (cloud servers). In all these cases, the development cycle requires the programmer to work remotely — and remote debugging with existing tools carries an extremely high cost.

Empirical studies cited in the dissertation show that, on average, **10.5 minutes per hour of coding** are spent redeploying applications to fix bugs. Existing solutions (JPDA for Java, the .NET debugger, GDB for C/C++) were evaluated and all exhibit shortcomings with respect to four properties that Papoulias defines as desirable for an ideal remote debugging system:

1. **Interactiveness**: the ability to incrementally update all parts of a remote application without losing the execution context.
2. **Instrumentation**: the ability to alter the semantics of a running process to aid debugging.
3. **Distribution**: the ability to adapt the communication framework at runtime, according to the requirements of the remote target.
4. **Security**: the availability of authentication and access control mechanisms.

The proposed answer is the **Mercury** model — and Seamless was created specifically to support the **distribution** property within Mercury. It is component 6 of the dissertation's formal contributions, described literally as *"an implementation of an adaptive middleware to support distribution under different communication contexts"*.

### 1.2 The Ecosystem Timeline

The trajectory of the ecosystem has three distinct phases, each with a central protagonist:

**Phase 1 — Research (2012–2015): Papoulias / INRIA**
Seamless is born as research infrastructure. Version 0.4 for Pharo 3.0. Focus on proving the concept of a reflective, adaptive middleware. Documented in the paper *"Seamless: A Reflective Middleware for Pharo"* (2015).

**Phase 2 — Redesign and Maturation (2016–2017): Denis Kudriashov**
Complete redesign with the introduction of Basys as the network layer. Version 0.8.2, Pharo 5 and 6. Publication of the blog *"Working on Pharo Smalltalk"* with detailed technical posts on each component. Development of RemoteDebuggingTools, renamed TelePharo. Presentation at ESUG 2016 (second place in the Innovation Technology Competition).

**Phase 3 — Practical Applications and IoT (2018–2021): Allex Oliveira et al.**
Allex Oliveira, Steven Costiou, Stéphane Ducasse and Serge Stinckwich consolidate the ecosystem in the book *"A PharoThings Tutorial"* (2021). PharoThings makes the power of the Seamless/TelePharo stack accessible for IoT development on Raspberry Pi, Arduino, and other embedded devices. It is the most concrete demonstration that Papoulias's original hypothesis worked in practice.

---

## Part II — Conceptual Foundations

### 2. What Seamless Is

Seamless is a **reflective communication middleware for Pharo** that aims to make communication between objects across different Pharo images as transparent and natural as local communication. The most precise definition: **Seamless is an object-oriented, reflective and adaptive middleware** that reifies each step of the object distribution process, enabling both rapid prototyping and fine-grained optimisation of distributed applications.

### 2.1 The Distribution Spectrum

A central concept for understanding Seamless is the spectrum of distributed communication paradigms:

```
TRANSPARENT DISTRIBUTION ←————————————————→ REST (Stateless)
(Everything-By-Reference)                    (Everything-By-Value)

[-] coupled                     [+] decoupled
[-] implicit network traffic    [+] explicit traffic
[-] error-prone                 [+] easy to debug
[+] dynamic                     [-] static
[+] OO integration              [-] procedural
[+] intuitive                   [-] less composable
```

Seamless positions the programmer **in the middle** of this spectrum, with tools to move along it as needed. The central idea is that the programmer should be able to prototype quickly without worrying about distribution, and then optimise by using profiling to identify where excessive coupling lies.

### 2.2 The Three Distribution Rules

The fundamental table for understanding the behaviour of any remote call:

| Object Type                   | Distribution Behaviour               |
|-------------------------------|--------------------------------------|
| Terminal instance             | By value (serialised/copied)         |
| Composite object (local)      | By reference (proxied)               |
| Proxy (already remote)        | Dereferenced (original object)       |

By default, instances of `Boolean`, `Character`, `Number`, `String`, `Symbol`, `UndefinedObject`, `Color` and `Point` are passed by value. All other objects are proxied.

### 2.3 Networks of Distributed Objects

The central mental model is that of an **object network** that spans multiple Pharo images. There is no "client" and "server" in the classical sense — any node can send and receive messages. Each participating image maintains a distribution table of locally exported objects and imported proxies of remote objects.

---

## Part III — Ghost: The Proxy System

### 3. Why Ghost Exists

For Seamless to create transparent proxies of any kind of object, it relies on **Ghost**, developed by Mariano Martinez Peck, Noury Bouraqadi, Stéphane Ducasse, Luc Fabresse and Marcus Denker.

The traditional approach to implementing proxies in Smalltalk uses `doesNotUnderstand:` (DNU): a minimal object is created, and every ununderstood message is caught by the DNU and redirected. This approach has severe limitations: it is not stratified, not uniform (cannot proxy classes or methods), does not intercept inherited messages, and complicates debugging because the debugger sends messages to the proxy that are inadvertently intercepted.

### 3.1 The Solution: `superclass: nil` and `doesNotUnderstand:`

Ghost uses a mechanism of the Pharo VM: **a class with no superclass** (`superclass: nil`). In Pharo, when the VM performs method lookup and finds no implementation anywhere in the inheritance chain, it sends `doesNotUnderstand:` to the receiver. With `superclass: nil`, the inheritance chain terminates at a single node — there is no `Object`, no `ProtoObject`, no inherited method of any kind. This means that virtually every message sent to an instance of `GHObjectGhost` falls directly into `doesNotUnderstand:`, which is defined on the class itself:

```smalltalk
doesNotUnderstand: aMessage
    ^self ghostBehaviour intercept: aMessage to: self
```

The only exceptions are methods explicitly declared on the class or in the `GHTMinimalGhost` trait (which defines `==`, `~~`, `perform:`, `yourself`, and similar) — those respond directly, without going through the `ghostBehaviour`. This is **controlled stratification**: the developer decides what is transparent to the ghost by explicitly declaring methods.

> **Historical note**: the original version of Ghost (Papoulias, 2012) used a different mechanism: the method dictionary of the proxy class was cleared at runtime, causing the VM to send `cannotInterpret:` to the receiver, which would then find the method in the superclass. The Kudriashov redesign (2016) replaced that mechanism with `superclass: nil`, which is simpler and more uniform. The current Seamless uses exclusively the Kudriashov version.

### 3.2 Ghost Architecture

> **Note — Historical vs. current architecture**: the original version of Ghost (Papoulias, dissertation 2012) and the Kudriashov redesign version (2016) have completely distinct class hierarchies. The Papoulias Ghost classes (`AbstractProxy`, `ProxyTrap`, `InterceptionDelegator`, `TargetBasedProxy`, `AbstractClassProxy`, `AbstractProxyHandler`, `SimpleForwarderHandler`, `Interception`) **do not exist in the current image** — they were completely replaced by the redesign. What follows first is the historical record; then, the actual architecture.

**Papoulias hierarchy (historical, absent from the current image):**
- `AbstractProxy` → root of all proxies
- `ProxyTrap` → class whose method dictionary was cleared (interception point via `cannotInterpret:`)
- `InterceptionDelegator` → implemented `cannotInterpret:`, created an `Interception` and delegated to the handler
- `TargetBasedProxy` → concrete proxy for regular objects
- `AbstractClassProxy` → base for class proxies
- `AbstractProxyHandler` / `SimpleForwarderHandler` → handler hierarchy
- `Interception` → object that reified the interception event

**Kudriashov architecture (current — classes present in the image):**
- `GHObjectGhost` (`superclass: nil`, `traitComposition: GHTMinimalGhost`) → root of all ghosts
  - `doesNotUnderstand: aMessage` → single interception point
  - `ghostBehaviour` → returns the associated `GHGhostBehaviour`
- `GHTMinimalGhost` → trait with explicitly permitted messages (`==`, `~~`, `perform:`, `yourself`, etc.)
- `GHGhostBehaviour` → processing behaviour; `send: aMessage to: aGhost` defines the logic
- `GHMetaLevel` → interception scope (`empty` intercepts everything; `standard` lets tool messages through)
- `GHObjectMutation` (originally `GHObjectVirus`) → allows "infecting" existing objects with ghost behaviour

### 3.3 Controlled Stratification

Ghost implements **controlled stratification**: the developer decides which messages the proxy should answer directly and which should be intercepted. In the current architecture, this is done by declaring methods directly on `GHObjectGhost` or on its traits — any method so declared responds normally, without going through the `ghostBehaviour`. The `GHTMinimalGhost` trait already provides a minimal set: `==`, `~~`, `perform:`, `yourself`, among others. Additional methods declared on subclasses (such as `identityHash`, to work correctly in hash-based collections, or `ghostBehaviour`, to allow Seamless to access the behaviour object) are also excluded from interception. `GHMetaLevel` refines this control: `GHMetaLevel empty` intercepts absolutely everything; `GHMetaLevel standard` lets development tool messages (such as `printString`, `class`) pass through normally, facilitating the debugging of new ghosts.

### 3.4 Ghost in the Redesigned Version (Kudriashov)

Denis expanded Ghost with additional concepts exposed in his 2016 blog. These are the components **effectively present in the current image**:

**GHGhostBehaviour**: Base class that defines the message-processing behaviour of a ghost. Every implementation answers: (1) how does the ghost behave? (method `send:to:`); (2) which messages are not part of the ghost logic? (method `currentMetaLevel`); (3) how to instantiate ghosts?

**GHObjectMutation** (originally `GHObjectVirus`, renamed as documented in Kudriashov's April 2016 blog post): Allows "infecting" an existing object with a special ghost behaviour. Denis demonstrated an example where infected morphs paint other morphs when they touch them on screen.

**GHMetaMessages**: Utilities for executing mirror primitives on objects without sending messages to them, avoiding infinite recursion when the ghost mechanism itself needs to introspect the object.

**GHMetaLevel**: Defines the interception scope. `GHMetaLevel empty` intercepts everything; `GHMetaLevel standard` lets tool messages (such as `printString`, `class`) through normally, which is useful for debugging new ghosts.

An example from the March 2016 blog post shows the power of the system: a ghost called `Learning` that dynamically learns which messages the Inspector sends to an object — implementing introspection over the inspector itself:

```smalltalk
Learning>>send: aMessage to: aGhost
  | learnedMethod |
  learnedMethod := studiedMessages at: aMessage selector ifAbsent: [nil].
  learnedMethod ifNil: [
    learnedMethod := Object lookupSelector: aMessage selector.
    studiedMessages at: aMessage selector put: learnedMethod].
  ^GHMetaMessages executeWith: aGhost andArguments: aMessage arguments
                  method: learnedMethod
```

---

## Part IV — Basys: The Network Layer

### 4. What Basys Is

Introduced by Denis Kudriashov in the 2016 redesign, **Basys** (`github://pharo-ide/Basys`) is a separate project that provides an **abstraction layer for networks requiring bidirectional communication** between clients and servers. The separation of concerns that Basys introduces is fundamental: network logic (TCP connections, socket pool, reconnection) is isolated from object distribution logic (proxies, serialisation, reference tables).

**SeamlessNetwork** inherits from `BasysNetwork` the logic for managing TCP connections, while adding the logic to serialise/deserialise object messages, create and manage proxies, and apply transfer strategies.

### 4.1 Basic Usage

```smalltalk
"Create the network on both sides"
network := SeamlessNetwork new.

"Server"
network startServerOn: 40422.

"Client"
remotePeer := network remotePeerAt: (TCPAddress ip: #[127 0 0 1] port: 40422).
remoteSmalltalk := remotePeer remoteEnvironment.

"Access a remote global object"
remoteTranscript := remoteSmalltalk at: #Transcript.
remoteTranscript open; show: 'remote message'; cr.

"Configurable transfer strategies:"
network transferByValue: (Instance of: Point).
network transferByReference: (Kind of: Class) withCacheFor: #(name).
```

---

## Part V — Seamless Internal Architecture

### 5. Classic Papoulias Version (Historical Reference)

> **Note**: all classes described in this section belong to the original Seamless architecture (Papoulias, 2013–2015) and **do not exist in the current image** — they were completely replaced by the Kudriashov redesign (2016). This section documents the original architecture for reference and understanding of the system's evolution.

#### 5.1 Low-Level Layer (Papoulias — historical)

**SeamlessConnection**: Bidirectional, asynchronous, event-driven communication abstraction. Same API regardless of the underlying protocol (TCP or HTTP).

**SeamlessTranscoder (Marshaller)**: Serialised and materialised information. Default: wrapped **Fuel** (a fast binary object-graph serialiser). Extensible to XML, JSON, etc.

**SeamlessTransporter**: Concrete subclasses managed actual communication between peers, knowing the supported channels and establishing appropriate connections.

**SeamlessObjectTransporter**: Object-oriented abstraction over the transporter. Instead of bytes, upper layers exchanged objects — instances of `SeamlessProtocol`.

**SeamlessProtocol**: Class hierarchy that defined the **open object protocol**. Instances contained data and metadata describing the semantics of the exchange.

**SeamlessProcessManager**: Managed the synchronous/asynchronous nature of communications. Suspended and resumed requesting processes as needed.

**SeamlessDistributionTable**: Reference table — tracked locally exported objects and proxies of remote objects. Implemented on top of Ghost.

#### 5.2 High-Level Layer (Papoulias — historical)

**SeamlessDeamon**: Entry point and orchestrator (Factory). Managed multiple sessions with different peers.

**SeamlessSession**: High-level view of a connection established after successful authentication.

**SeamlessDistributionStrategy**: Combined distribution policy with security policy to decide whether and how communication would proceed.

**SeamlessDistributionPolicy**: Decided how specific objects would be distributed: full serialisation, shallow serialisation, proxying, etc.

**SeamlessSecurityPolicy**: Authentication and restriction of access to objects and messages.

### 5.3 The Complete Cycle of a Remote Message

When `peer1` sends `remoteTranscript show: 'Hallo!'`:

1. **Interception**: The message arrives at the `SeamlessProxy`. Ghost intercepts via `doesNotUnderstand:`, which delegates to `self ghostBehaviour intercept: aMessage to: self`.
2. **`Message` object**: The selector and arguments are already encapsulated in a `Message` object (a native Pharo class). There is no separate `Interception` class in the current architecture.
3. **Distribution decision**: `'Hallo!'` is a `String` → passed by value (default rule for terminal instances).
4. **Serialisation**: The `TostTransport`/`TostTransporter` (the TostSerializer library) serialises the message and the remote object ID.
5. **Transmission**: Basys sends the bytes over the TCP connection.
6. **Reception and deserialisation**: In `peer2`, `SeamlessDistributedObjects` identifies the real receiver via the reference table.
7. **Local execution**: `show: 'Hallo!'` is sent to the real `Transcript` in peer2.
8. **Serialisation and return of the response**.
9. **Resumption**: The `SeamlessSyncRequestContext` resumes the process that was waiting in peer1.

---

## Part VI — The Component Ecosystem

### 6. Dependency Map

```mermaid
graph TD
    subgraph pharo_iot["pharo-iot"]
        PT["PharoThings"]
        FW["Firmata"]
        WP["WiringPi"]
    end

    subgraph pharo_ide["pharo-ide"]
        TP["TelePharo"]
        SL["Seamless"]
        GH["Ghost"]
        BS["Basys"]
        TCP["TCPServer"]
        RWL["ReadWriteLock"]
        OS["ObjectStatistics"]
        TS["TostSerializer"]
        OT["ObjectTravel"]
        CY["Calypso"]
    end

    subgraph dionisiydk["dionisiydk"]
        MK["Mocketry"]
        SS["StateSpecs"]
    end

    PT -->|requires| TP
    PT -->|requires| FW
    PT -->|requires| WP
    TP -->|requires| SL
    TP -->|requires| CY
    TP -->|requires| SS
    SL -->|requires| GH
    SL -->|requires| BS
    SL -->|requires| RWL
    SL -->|requires| TS
    SL -->|optionally| OS
    SL -->|tests| MK
    BS -->|requires| TCP
    BS -->|tests| MK
    TS -->|requires| SS
    TS -->|requires| OT
    OT -->|requires| SS
    OS -->|requires| SS
    OS -->|tests| MK
```

**ObjectStatistics**: An OLAP Cube tool for object analysis. Used by SeamlessLogger to display messages by receiver class, by selector, and bytes transferred. With it, Denis reduced the overhead of opening the remote debugger from 800 to 13 messages.

**TostSerializer** (project name; the main classes are `TostTransport` and `TostTransporter`): An object-graph serialiser developed by Kudriashov. Handles circular references and serialisation of proxies.

**ReadWriteLock**: A reader-writer lock to protect `SeamlessDistributedObjects` in concurrent scenarios.

**Mocketry**: A mocking framework for the ecosystem's tests. Allows creating mocks without special context variables, stubbing any object including globals.

---

## Part VII — TelePharo: The Remote IDE

### 7. From Research to Tool

TelePharo (trajectory: RemoteDebuggingTools → PharmIDE → TelePharo) is the most sophisticated application built on top of Seamless. The name adopts the prefix "tele" (action at a distance) to communicate its purpose: working remotely with Pharo images as if they were local.

### 7.1 Available Tools

**Remote Playground** (`remotePharo openPlayground`): Executes Smalltalk code directly in the remote image. Supports `doIt`, `printIt` and `inspectIt` on remote objects.

**Remote System Browser** (`remotePharo openBrowser`): Browses, creates and edits packages, classes and methods in the remote image. The window displays the server's IP address to confirm it is operating remotely.

**Remote Inspector** (`remoteBoard inspect`): Inspects the state of remote objects. For devices with GPIO, shows the pin diagram with green/red icons indicating HIGH/LOW state in real time.

**Remote Process Browser** (`remotePharo openProcessBrowser`): Lists processes running in the remote image. Allows terminating processes, inspecting stacks.

### 7.2 Connection and Management

```smalltalk
"Connect by hostname or IP"
remotePharo := TlpRemoteIDE connectTo: (TCPAddress ip: #[192 168 1 200] port: 40423).

"Open tools"
remotePharo openPlayground.
remotePharo openBrowser.
remotePharo openProcessBrowser.

"Save the remote image"
remotePharo saveImage.

"Bring changes from remote to local (synchronisation for Git)"
remotePharo applyChangesToClient.

"Disconnect all sessions"
TlpRemoteIDE disconnectAll.
```

The `applyChangesToClient` method loads the Epicea events from the remote image and applies them to the local image, enabling version control (via Git) of code developed remotely.

---

## Part VIII — PharoThings: Distributed Objects Meet the Physical World

### 8. The Book by Allex Oliveira et al.

In 2021, Allex Oliveira, Steven Costiou, Stéphane Ducasse and Serge Stinckwich published *"A PharoThings Tutorial"* — 132 pages documenting the state of the art of IoT development with Pharo. The book is the most comprehensive practical proof that Papoulias's hypothesis worked: it is possible to interactively develop and debug software on resource-constrained devices, using local development environment tools as if the remote objects were local.

PharoThings is built on TelePharo, which is built on Seamless, which uses Ghost and Basys. The complete stack is in operation.

### 8.1 Philosophy

PharoThings applies Pharo's OOP model directly to IoT development. The GPIO pins of a Raspberry Pi are **first-class objects** with messages. An I2C sensor is an **object** that responds to messages like `readTemperature`. The board itself is an **object** that manages its devices. The programmer never consults hardware registers directly — they only send messages to objects.

### 8.2 Architecture of a PharoThings Application

PharoThings organises its abstractions into three hierarchical levels that directly reflect the physical structure of the hardware.

**Board**: The root object. `RpiBoard3B` represents the Raspberry Pi 3B/3B+/2B — the entry point that manages the lifecycle of all objects connected to it. The board knows its physical connectors and maps pin names to real `PotGPIO` objects via `pinWithId:` and `pinLike:`. It is also the object that TelePharo exposes remotely: when `RpiBoard3B current` is evaluated in a remote image via Seamless, what arrives on the developer's laptop is a `SeamlessProxy` to that object — every message sent to the proxy travels across the Basys network and executes on the Raspberry Pi's ARM processor.

**Device**: A high-level domain object that encapsulates a physical component. A BME280 sensor, an LED, a button — each is an instance of a subclass of `PotDevice`, with clear domain messages (`readTemperature`, `toggleDigitalValue`) that completely hide the underlying hardware protocol (I2C, SPI, digital GPIO). The device is registered with the board via `installDevice:`, which triggers the auto-wiring mechanism via Slots: PharoThings inspects the instance's slots via reflection, identifies those of type `PotGPIO`, and fills each one with the corresponding pin object from the board — without any manual configuration code.

**Pin / GPIO**: The finest-grained abstraction. Each GPIO pin of the Raspberry Pi is an object with state (`value`, `ioMode`) and behaviour (`beDigitalOutput`, `toggleDigitalValue`, `writePWMValue:`). Pins are accessible via the board and exposed by the remote inspector as context variables `gpio0`–`gpio40`, whose values reflect the physical state of the pin in real time.

This design allows the same application logic to work with different boards (`RpiBoardBRev1`, `RpiBoardBRev2`, `RpiBoard3B`) without any changes to the domain code.

### 8.4 Transparent Distribution in Practice

The cycle of a PharoThings remote development session illustrates how Seamless, TelePharo and PharoThings collaborate invisibly to the programmer.

**Establishing the connection**: `TlpRemoteIDE connectTo:` initiates the TCP handshake via Basys. On the Raspberry Pi, a `TlpRemoteUIManager` was already registered as the system's `UIManager` since startup. The client receives a proxy to that object, active for the duration of the connection. From that moment on, any unhandled error on the server automatically opens an interactive Debugger on the developer's screen — behaviour implemented by the `UIManager` hijacking described in Part VII.

**Obtaining the remote board**: Evaluating a block remotely via `remotePharo evaluate:` serialises the block with TostSerializer, transmits it via Basys, executes it on the ARM, and returns the result as a `SeamlessProxy` in the local image. The proxy is not a copy of the board — it is a reference to the real board. No state is transferred at this point; state only travels when a message is sent to the proxy and the response comes back.

**Live inspection**: Inspecting the board proxy opens an `StInspector` (Pharo 13) over the remote object. On each refresh cycle, the inspector sends introspection messages to the proxy — which Seamless forwards to the real board — and receives back the slot values (pin states, installed devices) as by-value objects. The pin diagram with HIGH/LOW indicators shown in the inspector window reflects the real-time GPIO state, not a snapshot.

**Development cycle**: Code written in the Remote Playground or in the inspector's evaluation panel executes directly on the Raspberry Pi. Classes and methods created remotely via the Remote Browser reside in the device's image. `remotePharo applyChangesToClient` reads the Epicea events generated remotely and applies them to the local image — allowing code developed and tested directly on the hardware to be committed to Git, without file transfer, without restart.

---

## Part IX — The Distributed Object Graph

### 9. PotRemoteBoard: The Board Seen from Afar

When PharoThings operates in remote mode, the object the developer manipulates is not an `RpiBoard3B` — it is a `PotRemoteBoard`. This distinction is central, and its nature is precise: `PotRemoteBoard` **is not a proxy** — it is an ordinary wrapper object (`superclass: Object`) with three instance variables: `name`, `proxy` and `localCopy`. The `proxy` is the actual `SeamlessProxy` — an instance of `GHObjectGhost` that intercepts messages and forwards them across the network. `PotRemoteBoard` encapsulates that proxy and adds PharoThings-level metadata (the board's name, a local copy for offline inspection). On the developer's side, application code remains identical to that of a local board; on the network side, every message delegated to `proxy` travels the complete path: `TostTransport` → Basys TCP → deserialisation on the ARM → execution → serialised return.

What emerges is a **distributed object graph**: the board proxy, each device installed on it accessible as a proxy, each GPIO pin as a proxy. Navigating this graph via the Inspector — drilling into the sensor, then into its I2C registers, then into its readings — is a sequence of Seamless messages, each potentially crossing the network, completely transparently to the code that sends them.

The only visible boundary is the return value of certain messages: small, immutable objects (numbers, strings, booleans) return by value — a copy arrives on the client side. Composite objects with state return by reference — a proxy. This is the same rule from the distribution spectrum described in Part II, applied automatically to IoT hardware.

**`SessionManager`** manages the lifecycle of this connection on the server side: it holds the reference to the active board, ensures the board is not collected by the garbage collector while the session is open, and exposes the session so that TelePharo can register the correct `TlpRemoteUIManager`. It is the coordination point between PharoThings and TelePharo on the device.

---

## Part X — The Device Pattern: Composition and Lifecycle

### 10. PotDevice: The Physical Component as a Domain Object

`PotDevice` is PharoThings's central abstraction for physical components: an object that aggregates GPIO pins, implements a behaviour and has an explicit lifecycle. The pattern solves a real IoT modelling problem — an I2C sensor uses two or more pins, has configuration registers to initialise, and produces readings that depend on a specific byte sequence from the protocol. Without the device abstraction, application code mixes business logic with hardware protocol.

**Slot-based auto-wiring**: the mechanism by which `installDevice:` automatically fills the device's pins is pure reflection. The board inspects the instance's slots, identifies those declared as `PotGPIO`, and assigns each one the corresponding pin object from the board — determined by the GPIO number expected by the device or by the position in the connector. The developer defines the class's slot structure; the board does the wiring. No pin initialisation code in the application code.

**Composition**: devices can aggregate other devices. A `PotWaterAlarm` holds references to a humidity sensor (`PotBME280Device`) and an LED actuator — both already individually installed and auto-wired. The alarm device itself is then installed on the board via `installDevice:`, which forks a Pharo monitoring process that reads the sensor and triggers the LED according to the threshold. The result is an object hierarchy whose root is the alarm and whose leaves are the physical pins.

**Lifecycle**: `connect` and `disconnect` are the messages that control the active state of a device. `connect` initialises the pins (configures I/O modes via WiringPi or Firmata) and, for devices that use monitoring processes, forks the green process. `disconnect` terminates the process and releases the pins. This explicit lifecycle is what allows `remotePharo saveImage` to function as a deployment mechanism: the complete application state — including running processes — is serialised into the image. On the next Raspberry Pi boot, the image is restored and the application resumes exactly where it left off.

**Remote inspectability**: since each device is an ordinary Pharo object, inspecting it remotely via Seamless is immediate. The inspector navigates the device's object graph — sensor, LED, monitoring process — each node being a proxy that resolves messages on the device side. Modifying the alarm's humidity threshold while it is running is sending a message to the proxy, which executes on the ARM and alters the real object's state — interactive development applied to physical hardware.

---

## Part XI — Architectural Patterns in PharoThings Applications

### 11. Three Recurring Patterns

PharoThings applications, regardless of their domain, converge on three architectural patterns that reveal how Pharo's OO model extends naturally to hardware.

### 11.1 Concurrent Processes as First-Class Objects

In Pharo, concurrency is expressed via green processes — lightweight processes managed cooperatively by the VM, without operating-system threads. A continuous behaviour (sensor polling, LED animation, periodic data transmission) is encapsulated in a subclass whose start method forks a block: the block becomes a named, visible and controllable process.

The weather station demonstrates this pattern with two independent processes that share the same physical devices: `DisplayLCD` updates the LCD every second; `PostData` transmits to ThingSpeak every sixty. Both are instances of subclasses of a common superclass `WeatherStation` that holds references to the BME280 sensor and LCD display installed via `installDevice:`. The shared hardware requires no explicit synchronisation because sensor reads are stateless — each call to `readTemperature` generates an independent I2C sequence.

TelePharo's Remote Process Browser displays these processes as Seamless proxies. Terminating them, inspecting their stacks, or altering delay parameters while they are running are direct operations on remote objects — the same model of interactive development that Papoulias defined as the central objective of his dissertation.

### 11.2 HTTP as an Application Layer Without a Framework

Pharo includes Zinc (`ZnServer`, `ZnClient`, `ZnResponse`) in the base image. When the image runs on the Raspberry Pi, starting an HTTP server is a matter of instantiating and configuring an object — no separate process, no configuration file, no restart. The server processes requests through a delegate object that implements `handleRequest:`, method routing included.

The Zinc + GPIO combination reveals what Seamless makes possible: the LED controlled by an HTTP endpoint is the same `PotGPIO` object that the monitoring code also accesses. There is no serialisation layer between the HTTP logic and the hardware — it is a single Pharo object graph, part of which controls physical pins and part of which responds to TCP requests on port 8080. Developed and deployed by the same TelePharo cycle described in previous parts.

### 11.3 Firmata: The Same OO Model for Serial

Integration with Arduino via Firmata demonstrates the extensibility of PharoThings's driver layer. Firmata is a MIDI-based protocol over USB serial: structured bytes that command and read digital, analogue and PWM pins. PharoThings encapsulates this protocol behind the same message interface used for GPIO: `digitalPin:mode:`, `digitalWrite:value:`, `analogRead:`. Application code that uses an Arduino pin uses the same messages it would use for a Raspberry Pi pin.

The architectural consequence is that the same Pharo environment can simultaneously control a Raspberry Pi (via WiringPi/GPIO, exposed via Seamless/TelePharo) and an Arduino (via Firmata/USB, connected to the same image) — combining the processing and networking capability of the former with the real-time I/O and analogue converters of the latter. The boundary between the two is only which driver object is instantiated; the application logic sees no difference.

---

## Part XII — Synthesis and Legacy

### 12. The Complete Chain: From Papoulias to Oliveira

The ecosystem that emerged over a decade reveals a clear line of progression:

**Papoulias (2013–2015)** solved the theoretical problem: proved that a reflective, adaptive middleware is feasible and made high-quality remote debugging possible in Pharo. Seamless was born as a piece of research infrastructure.

**Kudriashov (2016–2017)** transformed the proof of concept into a usable product: complete redesign with Basys, reformulated Ghost, TostSerializer, ObjectStatistics, Mocketry, TelePharo. The communication overhead to open the remote debugger dropped from 800 to 13 messages.

**Oliveira, Costiou, Ducasse, Stinckwich (2019–2021)** closed the cycle with concrete applications: PharoThings put the entire stack into production for IoT development. The book demonstrated that the original vision works for controlling GPIOs, I2C sensors, LCD displays, web servers and Arduino, all from the comfort of a Pharo IDE running on the developer's computer.

### 12.1 Known Limitations

- **No distributed garbage collection**: exported objects are not collected automatically. Destroying the network with `network destroy` is necessary for cleanup.
- **No built-in security**: no authentication, no encryption. For production use, an external VPN is recommended.
- **Implicit coupling**: Papoulias's PingPong example demonstrates that a single remote call can generate hundreds of chained bidirectional messages. Profiling with SeamlessLogger/ObjectStatistics is essential.

### 12.2 The Distribution Spectrum: Final Synthesis

The most enduring conceptual contribution is Papoulias's spectrum. Rather than positioning Seamless as "the solution", it is positioned as a tool that allows the programmer to consciously navigate between two extremes — fully transparent distribution and stateless REST. Seamless exposes the controls for positioning oneself at any point on that spectrum and, with SeamlessLogger/ObjectStatistics, for understanding the consequences of each position.

PharoThings is where that spectrum meets the physical world: an LED that blinks is the result of a message that crossed a TCP network, was deserialised by TostSerializer, intercepted by a Ghost proxy, executed in a Pharo image running on a 1.4GHz ARM processor, which in turn wrote a bit to a GPIO pin that activated a transistor that lit a diode. All transparent. All objects. All Seamless.

---

*Document compiled from:*
- *Papoulias, N. "Seamless: A Reflective Middleware for Pharo (DRAFT)", INRIA/HAL, 2015*
- *Martinez Peck et al. "Ghost: A Uniform and General-Purpose Proxy Implementation", 2012*
- *Papoulias, N. "Remote Debugging and Reflection in Resource Constrained Devices", PhD Thesis, Université de Lille, 2013*
- *Kudriashov, D. Blog "Working on Pharo Smalltalk", 2016–2017 — dionisiydk.blogspot.com*
- *Oliveira, A.; Costiou, S.; Ducasse, S.; Stinckwich, S. "A PharoThings Tutorial", 2021*

*This document was generated using AI assistance. Created, manually reviewed and adjusted by: Allex OLIVEIRA*
