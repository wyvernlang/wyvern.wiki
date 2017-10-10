# Design-Drive Assurance in Wyvern

## Motivation

Modern languages provide good support for writing algorithms and data structures, but they do not provide good support for expressing and enforcing design at larger scale.
The engineering properties of programs - performance, maintainability, and security, among others - derive from their design [Bass et al., Software Architecture in Practice].

Wyvern programming language was originally conceived in 2012 as a "thought experiment" of trying to design a programming language from scratch while prioritising security above all else for every fundamental language design decision.
While we do prioritise security above programmer productivity and performance, we do not completely abandon the other goals outright as we want to create a language for the modern web (that includes a plethora of connected devices from IoT to Apps).

Our core observation, building on our experience in software engineering research was that as programs grow in scale and complexity, ensuring fidelity to design becomes more critical yet also more difficult.
Hence, Wyvern's ultimate goal is: _design-driven assurance._
Architecture is an example of design (at the highest level), and enforcing it at a programming language level would assure security guarantees (among others).

Large programs are by necessity implemented by teams.
Making sure that everyone on the team shares a design concept is difficult.
Even if everyone knows what the design should be, in the course of implementation engineers may discover that this design needs to change, or may make mistakes in implementing it correctly.
Therefore the design of the software as-implemented commonly diverges from the design as-intended, and as a result it fails to realize the critical engineering properties that the design was intended to achieve.

Security is a principal driver of Wyvern's design.
Existing high-level languages solve low-level security holes (e.g. buffer overflows).
Others enforce particular security issues, at a high cost in usability (e.g. Jif).
Wyvern aims to be a statically checked high level language that closes the low-level holes, but seeks general mechanisms that (A) are usable by programmers and (B) can be applied to a wide range of security-critical issues.
In the examples below we will show how we achieve some of these goals by utilising type specific languages [Wyvern's ECOOP 2014 paper] in place of domain specific languages and building on top of a capability-based security for the Wyvern module system design [Wyvern's ECOOP 2017 paper].

Modern languages allow programmers to hide information that is internal to a module, which is useful at small scales of development.
However, expressing and enforcing design at larger scales requires more:

* Hiding information at a scale larger than one module [ML's hierarchical modules] and constraining how modules interact [Sullivan's design value of modularity] - while also allowing modules to be loaded and linked dynamically [frameworks].

* Enforcing other forms of architectural constraints, such as requiring map-reduce tasks to be idempotent [Dean and Ghemawat, 2004], or requiring all network communication to use a certain protocol (e.g. HTTP for REST [Roy Fielding, 2000]).

Finally, we note that the existing model-based approaches or architecture control languages aim to *express* but not *enforce* architectural constraints - the latter being one of the main goals of Wyvern.

### Can't we just extend an existing language?

It would be convenient to modify existing languages to make them better support large-scale design, and indeed some of the work in our research groups (and much excellent work elsewhere) focuses on this goal.
However, fundamental limitations of today's languages mean that we cannot solve these problems as add-ons as successfully as if we design a language from scratch.
For example, capability-safety is one innovation we are applying in Wyvern.
Prior research has explored making existing statically-typed languages capability-safe, but with significant design compromises: the standard libraries have to be redesigned [Joe-E], a barrier to use almost as large as adopting a new language.
With a newly designed language, we can focus on solutions to the problem that not only solve the problem more elegantly, but are also conceptually closer to today's engineering practice, increasing usability (also one of Wyvern's major goals).

Capability-safety is just one example; module systems, extensible notation facilities, and means of reasoning about state are all areas where we believe that a from-scratch language design can make fundamental advances over building on today's languages.
Even if we could design one of these on top of a carefully-chosen existing language, these dimensions work together: for example, our module system, our capability safety approach and our language extension mechanisms each gain from being able to rely on the design of the others.
The sum is greater than the parts, and making all of these advances while also dealing with the design mistakes in legacy languages would result in an unusable system.

By departing from the restrictions of traditional programming language design, we are able to explore new portions of the programming language design space that avoid an inevitable tradeoff between assurance and usability/expressiveness.
Concurrent efforts by large companies tend to be more conservative.
We have a team with expertise that crosses PL/SE/HCI and is not prematurely tied to one paradigm.

Finally, we expect that new languages will be developed and popularized in the future, as they have throughout computing history thus far.
The designers of those languages need guidance from researchers on how to make these languages fundamentally, not just incrementally, better.


## Goals

The goal of the Wyvern programming language is to make software engineers more effective when doing large-scale secure software development.

Wyvern does this in three primary ways:

* Allowing engineers to express design constraints that underlie critical system-level properties of the application.

* Providing tools to rigorously enforcing those properties in the implementation of the system.

* Following usability principles to ensure that the facilities above enhance developer productivity rather than interfere with it.


## Design Principles

Wyvern follows the following design principles in order to achieve its goals:

* Rigorous and powerful properties.  Compare Wyvern's pure data structures to C++'s non-rigorous const.  Also compare them to weaker properties such as final fields.  PL theory to the rescue!

* Understanding of large-scale development principles.  SE theory to the rescue!

* Local reasoning.  Design declared locally, enforced globally.  Errors are purely local, except for referring to definitions that either surround or are explicitly referenced in the code that triggered the error.

* Predictable.  All checking algorithms should be decidable (thus Julian Mackay's work on decidable type members) so they do not fail in unexpected (and hard-to-solve) ways.  Locality (above) helps with this.  HCI theory to the rescue!

TODO: More here... also organize into top-level groupings.

TODO: integrate security here too in a comprehensive way


## Scientific Approach

The following outlines some of the research goals for the Wyvern project.,
We aim to be very explicit about how we use PL research results in influencing the design of the language.

TODO: research goals (overlaps some with discussion elsewhere)

TODO: incorporating research in our design

* Complimentary roles of experiment (Hanenberg-style - see Aug 2017 IEEE Computer article) and qualitative research methods.


## Wyvern Examples

This section goes through the most important concrete aspects of Wyvern's design by utilising real code examples available on the GitHub "wyvernland/wyvern" repository.

### Example 1: TSL's.

TO INSERT.

### Example 2: Modules.

TO INSERT.

### Example 3: FFI and Resources.

TO INSERT.

### Example 4: Interoperability with Java and/or Python.

TO INSERT.


## RATIONALE: How does Wyvern's design derive from the goals and principles?

TODO.


## FUTURE AND RATIONALE: What is the future for Wyvern, and how does that derive from the goals and principles?

Internet of things - enable (and constrain) interaction between modules in small devices; exist in a larger ecosystem and conform to the ecosystem's rules.
Enforce limits on devices: the individual connected IoT device would have low level code interacting directly with the hardware and the network.
To allow such small devices to interact with the rest of the distributed ecosystem while preserving the architectural assurances, we envision each device proving a set of assurances to enable access to a selection of services available as part of the large system.
For example, a device might need to expose and prove it's low level code does not have access to any user sensor data to be allowed to connect to the internet to prevent it from leaking user data over the network.
A completely separate part of the device would have access to user sensor data that is going to be kept offline as part of the security guarantee.


Random notes below here
=======================

* **Hierarchical and graph-based information hiding**.  TODO.  Hierarchy lie ML modules.  graph-based like module dependencies, e.g. in Java 9.  But need to combine these.

* **Dynamic composition**.  TODO.  E.g. not like ML modules

* **Localized expression of global properties**.  TODO.  E.g. not like the graph-based dependencies in Java 9, which are scattered; hard to tell if these are intentional or not; local changes can violate global properties without warning.

* Architectural constraints (e.g. on sharing of data, or of resource use).

Major industrial languages--we'll take Java as an example--don't even provide the ability to hide information hierarchically (even with Java 9's module support, you can't make a method public to a cluster of packages but private outside that, unless you hide the containing class to).  A few research languages (notably include ML) support hierarchical information hiding, but the module system is static, in that ...