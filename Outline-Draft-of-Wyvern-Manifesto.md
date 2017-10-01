# MOTIVATION: Why another programming language?

The engineering properties of programs--performance, maintainability, and security, among others--derive from their design [Bass et al., Software Architecture in Practice].
As programs grow in scale and complexity, ensuring fidelity to design becomes more critical yet also more difficult.
Large programs are by necessity implemented by teams.
Making sure that everyone on the team shares a design concept is difficult.
Even if everyone knows what the design should be, in the course of implementation engineers may discover that this design needs to change, or may make mistakes in implementing it correctly.
Therefore the design of the software as-implemented commonly diverges from the design as-intended, and as a result it fails to realize the critical engineering properties that the design was intended to achieve.

Today's languages provide good support for writing algorithms and data structures, but they do not provide good support for expressing and enforcing design at larger scales.
Modern languages allow programmers to hide information that is internal to a module, which is useful at small scales of development.
However, expressing and enforcing design at larger scales requires more:

* Hiding information at a scale larger than one module [ML's hierarchical modules] and constraining how modules interact [Sullivan's design value of modularity] -- while also allowing modules to be loaded and linked dynamically [frameworks].

* Enforcing other forms of architectural constraints, such as requiring map-reduce tasks to be idempotent [Dean and Ghemawat, 2004], or requiring all network communication to use a certain protocol (e.g. HTTP for REST [Roy Fielding, 2000]).

Less organized below here
=========================

* **Hierarchical and graph-based information hiding**.  TODO.  Hierarchy lie ML modules.  graph-based like module dependencies, e.g. in Java 9.  But need to combine these.

* **Dynamic composition**.  TODO.  E.g. not like ML modules

* **Localized expression of global properties**.  TODO.  E.g. not like the graph-based dependencies in Java 9, which are scattered; hard to tell if these are intentional or not; local changes can violate global properties without warning.

* Architectural constraints (e.g. on sharing of data, or of resource use).

Major industrial languages--we'll take Java as an example--don't even provide the ability to hide information hierarchically (even with Java 9's module support, you can't make a method public to a cluster of packages but private outside that, unless you hide the containing class to).  A few research languages (notably include ML) support hierarchical information hiding, but the module system is static, in that 

## Can't we just extend an existing language?

# GOALS: What is Wyvern supposed to be good for?

# PRINCIPLES: What design principles does Wyvern follow in order to achieve those goals?

# DESIGN: What are the most important concrete aspects of Wyvern's design?

# RATIONALE: How does Wyvern's design derive from the goals and principles?

# FUTURE AND RATIONALE: What is the future for Wyvern, and how does that derive from the goals and principles?
