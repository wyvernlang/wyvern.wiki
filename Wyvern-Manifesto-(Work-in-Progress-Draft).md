# Design-Driven Assurance in Wyvern

## Motivation

Wyvern is a new programming language designed from the ground up to support highly productive development of secure software systems.
While the language is general purpose, we are especially interested in emerging application areas such as the web, mobile devices, and the internet of things.

Achieving high productivity and high security simultaneously may seem daunting, as there are clear tradeoffs between existing approaches that have been taken to achieve these goals.
For example, we could seek to increase security by fully specifying a program's intended behavior and security properties and then verifying the code against that specification, but this could be achieve only at very high cost in programmer time.

The key insight behind Wyvern's design is that we can leapfrog current languages both in productivity and security by providing better support for _expressing and enforcing large-scale design_.
Better support for design is important because design drives the core engineering properties of programs: issues like performance, maintainability, and security, among others [Bass et al., Software Architecture in Practice].
Our observation, grounded in software engineering research and experience, is that as programs grow in scale and complexity, ensuring fidelity to design becomes more critical yet also more difficult.
Large programs are by necessity implemented by teams, but making sure that everyone on the team shares a design concept is difficult.
Even if everyone knows what the design should be, in the course of implementation engineers may discover that this design needs to change, or may make mistakes in implementing it correctly.
Therefore the design of the software as-implemented commonly diverges from the design as-intended, and as a result it fails to realize the critical engineering properties that the design was intended to achieve.

Unfortunately, while modern languages provide good support for expressing the low-level design of algorithms and object structures, they do not provide good support for expressing and enforcing design at larger scales.
Such support must include, at a minimum: strong, statically enforced interfaces; good support for the dynamic composition required in modern designs; and statically enforced constraints on how high-level components use each other as well as system resources.
We know of no programming language that has good support for more than one of these three; no existing language supports the last one well.

### Usable Design-Driven Assurance

Wyvern's goal is to support _usable design-driven assurance._
Through mechanisms that express and enforce important aspects of large-scale design in a usable way, Wyvern enables architects to build in assurance of the properties most critical to their systems.
Examples of these design properties include:

* Hiding information at a scale larger than single modules [ML's hierarchical modules], while also allowing modules to be multiply instantiated and dynamically linked [Object-Oriented Frameworks]

* Restricting dependencies between modules [Sullivan's design value of modularity], and use of system resources by different modules in the system [Googla's Caja]

* Enforcing architectural constraints such as use of safe libraries [Google's approach to command injection], or restrictions on side effects of a task [MapReduce, Dean and Ghemawat, 2004] or network communication protocols [REST, Roy Fielding, 2000].

Important to Wyvern's philosophy is a focus on usability.
We eschew full proofs as well as powerful, but difficult-to-use type systems such as information flow types [Jif].
On the other hand, Wyvern leverages and builds upon now-standard approaches such as type soundness and memory safety that provide assurance and support for design at the low-level.
Our enforcement of higher-level design properties uses lightweight, high-leverage mechanisms such as simple type system extensions, restricted reflection, and capabilities.
These mechanisms are designed to support understandability; to allow engineers to reason locally, even about global properties; and to provide predictable and useful feedback when developers violate design constraints.


### Can't we just extend an existing language?

It would be convenient to modify existing languages to make them better support large-scale design, and indeed some of the work in our research groups (and much excellent work elsewhere) focuses on this goal.
However, fundamental limitations of today's languages mean that we cannot solve these problems as add-ons as successfully as if we design a language from scratch.
For example, capability-safety is one innovation we are applying in Wyvern.
Prior research has explored making existing statically-typed languages capability-safe, but with significant design compromises: the standard libraries have to be redesigned [Joe-E], a barrier to use almost as large as adopting a new language.
With a newly designed language, we can focus on solutions to the problem that not only solve the problem more elegantly, but also increase usability by staying closer to today's engineering practice.

Capability-safety is just one example; module systems, extensible notation, and means of reasoning about state are all areas where we believe that a from-scratch language design can make fundamental advances over building on today's languages.
Even if we could design one of these on top of a carefully-chosen existing language, these dimensions work together: for example, our module system, our capability safety approach, and our language extension mechanisms each gain from being able to rely on the design of the others.
The sum is greater than the parts, and making all of these advances while also dealing with the design mistakes in legacy languages would result in an unusable system.

By departing from the restrictions of traditional programming language design, we are able to explore new portions of the programming language design space that bypass otherwise inevitable tradeoffs between assurance and usability.
Concurrent language design efforts in large companies such as Google and Mozilla are worthy, but tend to be more conservative.
We benefit not only from a larger design space, but from a team that has expertise crosscutting the areas of programming language, software engineering, and human-computer interaction, as well as multiple programming language paradigms.

Finally, we expect that new languages will be developed and popularized in the future, as they have throughout computing history thus far.
The designers of those languages need guidance from researchers on how to make these languages fundamentally, not just incrementally, better.
We hope that Wyvern's design will add to the set of guidance from which future language designs can draw.

-----
Work in progress below here
-----

## Design Principles

Wyvern achieves its goals by following a set of design principles derived from three major subfields: programming languages, software engineering, and human-computer interaction.

**Rigorously enforce powerful properties.**  Compare Wyvern's pure data structures to C++'s non-rigorous const.  Also compare them to weaker properties such as final fields.  Want hard guarantees for properties like security.  PL theory to the rescue!

**Facilitate communication of context-dependent design.**  Architects have to decide what's important.  Effect abstraction is a good example.  Expressing design directly facilitates communication; TSLs help with this.  SE theory to the rescue!

**Favor mechanisms that are simple, local, and predictable.**  Usability.

* Local reasoning.  Design declared locally, enforced globally.  Errors are purely local, except for referring to definitions that either surround or are explicitly referenced in the code that triggered the error.

* Predictable.  All checking algorithms should be decidable (thus Julian Mackay's work on decidable type members) so they do not fail in unexpected (and hard-to-solve) ways.  Locality (above) helps with this.  HCI theory to the rescue!

TODO: clean up this section.

FROM MEETING:

[11/10/17, 11:22:27 AM] Alex Potanin: 1. Rigorous enforcement of system-wide properties of heterogenous systems.

[11/10/17, 11:23:33 AM] Alex Potanin: 2. Enabling modular reasoning of properties that can provide global guarantees with clear secure composition and communication rules.

[11/10/17, 11:24:02 AM] Alex Potanin: 3. Prioritising: (1) security; (2) programmer productivity; (3) performance in such order.

[11/10/17, 11:24:56 AM] Alex Potanin: 4. Making every decision and trade off with the support of programmer usability and interviews, empirical studies and scientifically valid evidence in preference to the heuristic justifications.


## Scientific Approach

The following outlines some of the research goals for the Wyvern project.,
We aim to be very explicit about how we use PL research results in influencing the design of the language.

TODO: research goals (overlaps some with discussion elsewhere)

TODO: incorporating research in our design

* Complimentary roles of experiment (Hanenberg-style - see Aug 2017 IEEE Computer article) and qualitative research methods.

Impact: near-term impact is harder because we are a new PL.  We compensate with high-fidelity prototypes to use in case studies and other evaluations.  And we trade near-term impact for greater long-term impact.

## Wyvern Examples

This section goes through the most important concrete aspects of Wyvern's design by utilising real code examples available on the GitHub "wyvernland/wyvern" repository.

### Example 1: TSL's.

TO INSERT.

### Example 2: Modules, Decidability.

TO INSERT.

### Example 3: FFI and Resources.

TO INSERT.

### Example 4: Interoperability with Java and/or Python.

TO INSERT.

### Example 5: Effects (Darya, Aaron).

TO INSERT.

### Example 5: Software Architecture (Selva).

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


Wyvern programming language was originally conceived in 2012 as a "thought experiment" of trying to design a programming language from scratch while prioritising security above all else for every fundamental language design decision.
While we do prioritise security above programmer productivity and performance, we do not completely abandon the other goals outright as we want to create a language for the modern web (that includes a plethora of connected devices from IoT to Apps).

In the examples below we will show how we achieve some of these goals by utilising type specific languages [Wyvern's ECOOP 2014 paper] in place of domain specific languages and building on top of a capability-based security for the Wyvern module system design [Wyvern's ECOOP 2017 paper].

The goal of the Wyvern programming language is to make software engineers more effective when doing large-scale secure software development.

Wyvern does this in three primary ways:

* Allowing engineers to express design constraints that underlie critical system-level properties of the application.

* Providing tools to rigorously enforcing those properties in the implementation of the system.

* Following usability principles to ensure that the facilities above enhance developer productivity rather than interfere with it.


