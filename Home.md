What is Functional reactive programming (FRP)
----------------------------------------------
Suppose we have this code
```javascript
var a = 10, 
    b = 12,
    c = a + b;
//...later
onSomeEvent(function(eventData) {
  // do some computations involving eventData and the actual program state
  ...
  // update the state with the new computed values
  a = someValue;
  c = a + b;
});
```
In the imperative programming paradigm, and a context of traditional event/callback style; you usually respond to events, by doing some computations and update your program state (`a`, `b`, `c`) according to some defined rules. Put another way, the program consists of a serie of state mutations in response to input events.

In a FRP system
- events are viewed as streams of values
- mutable variable are replaced by **behaviours**, values that vary (possibly continuously) over time (or in reaction to events)

Historically, FRP was designed by [Conal Elliott and Paul Hudak in 1997](http://conal.net/papers/icfp97/), and used to implement a prototype of an animation library in Haskell, called [Fran](http://conal.net/fran/).

Originally Classic FRP (term used to describe original FRP formulation), distinguishes to key types:
- `Events` are stream of incoming value, each value is associated with it's time of occurrence
- `Behaviours` are dynamic values that vary over time.

and then defines a set of `combinators` to compose values of those types. for example the `merge` combinator can merge together 2 event streams to produce another stream that include all the occurrences from both 2 sources.

A key distinguishing FRP, from other reactive paradigms(like data-flow, observable) is **composability**. combination of event streams and behaviours produces another event streams/behaviours, which in turn can be combined with other blocks of the system, leading to a great deal of flexibility.

Classic FRP is precisely described by one of its creators, C. Eliott, [in this SO post](http://stackoverflow.com/questions/1028250/what-is-functional-reactive-programming):
>So, what is FRP? You could have invented it yourself. Start with these ideas:

>- Dynamic/evolving values (i.e., values "over time") are first class values in themselves. You can define them and combine them, pass them into & out of functions. I called these things "behaviors".

>- Behaviors are built up out of a few primitives, like constant (static) behaviors and time (like a clock), and then with sequential and parallel combination. n behaviors are combined by applying an n-ary function (on static values), "point-wise", i.e., continuously over time.

>- To account for discrete phenomena, have another type (family) of "events", each of which has a stream (finite or infinite) of occurrences. Each occurrence has an associated time and value.

>- To come up with the compositional vocabulary out of which all behaviors and events can be built, play with some examples. Keep deconstructing into pieces that are more general/simple.

>- So that you know you're on solid ground, give the whole model a compositional foundation, using the technique of denotational semantics, which just means that (a) each type has a corresponding simple & precise mathematical type of "meanings", and (b) each primitive and operator has a simple & precise meaning as a function of the meanings of the constituents. Never, ever mix implementation considerations into your exploration process.

>If you stick with these principles, I expect you'll get something more-or-less in the spirit of FRP.