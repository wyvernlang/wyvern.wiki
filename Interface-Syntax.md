Points of Agreement
* interfaces will be declared separately
* method signatures
* property signatures (separate from methods) - accessed with field syntax
* uniform access principle: properties can be implemented as methods
* keywords used to distinguish methods, properties, and (probably) types
* a default constructor is called using name of interface
  * may want to support non-default constructors with different names
* T? indicates an option T

Example

    interface Stack
        type T
        prop top : T?
        def push(T)
        def pop() : T?

Questions
* how to define type parameters?
  * Jonathan's bias: type members, with sugar Stack<T>
* what are the keywords?  One proposal:
  * def (method)
  * val (immutable)
  * prop (may change, but not directly assignable)
  * var (assignable)
  * type
