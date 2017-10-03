# MOTIVATION: Why another programming language?

The engineering properties of programs--performance, maintainability, and security, among others--derive from their design [Bass et al., Software Architecture in Practice].
As programs grow in scale and complexity, ensuring fidelity to design becomes more critical yet also more difficult.
Large programs are by necessity implemented by teams.
Making sure that everyone on the team shares a design concept is difficult.
Even if everyone knows what the design should be, in the course of implementation engineers may discover that this design needs to change, or may make mistakes in implementing it correctly.
Therefore the design of the software as-implemented commonly diverges from the design as-intended, and as a result it fails to realize the critical engineering properties that the design was intended to achieve.

NOTE: The above paragraph talks about enforcing architectural design for any kind of software. Isn’t this taking you away from the core business of web security? What is so different or special about web security that Wyvern solves up front, not a software architecture and design problem that it solves to deserve a title of “secure web language” not “architecture language”?

TODO: Security as a principle driver of Wyvern's design; should be more prominent.  High-level languages solve low-level security holes (buffer-overflows).  Others enforce particular security issues, at a high cost in usability (e.g. Jif).  Wyvern closes the low-level holes, but seeks general mechanisms that (A) are usable by programmers and (B) can be applied to a wide range of security-critical issues.  Examples: capability-based security, DSLs.

ALTERNATE THEME: design-driven assurance.  architecture is an example of design (at the highest level), assurance generalizes security.

Today's languages provide good support for writing algorithms and data structures, but they do not provide good support for expressing and enforcing design at larger scales.
Modern languages allow programmers to hide information that is internal to a module, which is useful at small scales of development.
However, expressing and enforcing design at larger scales requires more:

* Hiding information at a scale larger than one module [ML's hierarchical modules] and constraining how modules interact [Sullivan's design value of modularity] -- while also allowing modules to be loaded and linked dynamically [frameworks].

* Enforcing other forms of architectural constraints, such as requiring map-reduce tasks to be idempotent [Dean and Ghemawat, 2004], or requiring all network communication to use a certain protocol (e.g. HTTP for REST [Roy Fielding, 2000]).

NOTE: Again this is talking about just one kind of mechanism: encapsulation. Why is this mechanism more important than others? Why is it particularly relevant to security?

Q: do we need to mention that s/w arch-based approaches, or model-based approaches, don't enforce architectural constraints, and/or restrict expressiveness too much?  A: yes, but perhaps outside the main line of argument?

## Can't we just extend an existing language?

It would be convenient to modify existing languages to make them better support large-scale design, and indeed some of the work in our research groups (and much excellent work elsewhere) focuses on this goal.  However, fundamental limitations of today's languages mean that we cannot solve these problems as add-ons as successfully as if we design a language from scratch.  For example, capability-safety is one innovation we are considering in Wyvern, as discussed below.  Prior research has explored making existing statically-typed languages capability-safe, but with significant design compromises: the standard libraries have to be redesigned [Joe-E], a barrier to use almost as large as adopting a new language.  With a newly designed language, we can focus on solutions to the problem that not only solve the problem more elegantly, but are also conceptually closer to today's engineering practice, increasing usability (one of Wyvern's major goals, see below).

Capability-safety is just one example; module systems, extensible notation facilities, and means of reasoning about state are all areas where we believe that a from-scratch language design can make fundamental advances over building on today's languages.  Even if we could design one of these on top of a carefully-chosen existing language, these dimensions work together: for example, our module system, our capability safety approach and our language extension mechanisms each gain from being able to rely on the design of the others.  The sum is greater than the parts, and making all of these advances while also dealing with the design mistakes in legacy languages would result in an unusable system.

Finally, we expect that new languages will be developed and popularized in the future, as they have throughout computing history thus far.  The designers of those languages need guidance from researchers on how to make these languages fundamentally, not just incrementally, better.

NOTE: I thought the main reason Wyvern was designed from scratch is because of a “thought experiment” of what would happen if instead of productivity or performance, security was primary design goal for the language design decisions at every single decision point (to cite Bush ;-))?

Alex asks: why are the mechanisms in Wyvern not so restrictive that you can't express anything?  A: by departing from the restrictions of traditional programming language design, and that enables us to explore new portions of the PL design space that avoid an inevitable tradeoff between assurance and usability/expressiveness.  Concurrent efforts by large companies tend to be more conservative.  We also have a team with expertise that crosses PL/SE/HCI and is not prematurely tied to one paradigm.


# GOALS: What is Wyvern supposed to be good for?

The goal of the Wyvern programming language is to make software engineers more effective when doing large-scale software development.  Wyvern does this in three primary ways:

* Allowing engineers to express design constraints that underlie critical system-level properties of the application.

* Providing tools to rigorously enforcing those properties in the implementation of the system.

* Following usability principles to ensure that the facilities above enhance developer productivity rather than interfere with it.

# PRINCIPLES: What design principles does Wyvern follow in order to achieve those goals?

* Rigorous and powerful properties.  Compare Wyvern's pure data structures to C++'s non-rigorous const.  Also compare them to weaker properties such as final fields.  PL theory to the rescue!

* Understanding of large-scale development principles.  SE theory to the rescue!

* Local reasoning.  Design declared locally, enforced globally.
Errors are purely local, except for referring to definitions that either surround or are explicitly referenced in the code that triggered the error.

* Predictable.  All checking algorithms should be decidable (thus Julian's work) so they do not fail in unexpected (and hard-to-solve) ways.  Locality (above) helps with this.  HCI theory to the rescue!

TODO: More here...also organize into top-level groupings.

TODO: integrate security here too in a comprehensive way

# SCIENTIFIC APPROACH: What are the research goals for the Wyvern project, and how do we use PL research results in influencing the design of the language?

TODO: research goals (overlaps some with discussion elsewhere)

TODO: incorporating research in our design

* Complimentary roles of experiment (Hanenberg-style - see Aug 2017 IEEE Computer article) and qualitative research methods

# DESIGN: What are the most important concrete aspects of Wyvern's design?

# RATIONALE: How does Wyvern's design derive from the goals and principles?

# FUTURE AND RATIONALE: What is the future for Wyvern, and how does that derive from the goals and principles?

Internet of things - enable (and constrain) interaction between modules in small devices; exist in a larger ecosystem and conform to the ecosystem's rules.  Enforce limits on devices.  ALEX: please flesh this out


Notes below here
=========================

* **Hierarchical and graph-based information hiding**.  TODO.  Hierarchy lie ML modules.  graph-based like module dependencies, e.g. in Java 9.  But need to combine these.

* **Dynamic composition**.  TODO.  E.g. not like ML modules

* **Localized expression of global properties**.  TODO.  E.g. not like the graph-based dependencies in Java 9, which are scattered; hard to tell if these are intentional or not; local changes can violate global properties without warning.

* Architectural constraints (e.g. on sharing of data, or of resource use).

Major industrial languages--we'll take Java as an example--don't even provide the ability to hide information hierarchically (even with Java 9's module support, you can't make a method public to a cluster of packages but private outside that, unless you hide the containing class to).  A few research languages (notably include ML) support hierarchical information hiding, but the module system is static, in that 

