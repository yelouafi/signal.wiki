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
- `Events` are stream of incoming values, each value is associated with it's time of occurrence
- `Behaviours` are dynamic values that vary over time.

and then defines a set of operations to compose values of those types. for example the `merge` *combinator* can merge together 2 event streams to produce another stream that include all the occurrences from both 2 sources.

A key distinguishing FRP, from other reactive paradigms(like data-flow, observable) is **composability**. combination of event streams and behaviours produces another event streams/behaviours, which in turn can be combined with other blocks of the system, leading to a great deal of flexibility.

For example, there is a `until` *combinator* can be used to produce dynamic value in reaction to events. Observe this pseudo-code
```
color = 'red' until leftButtonDown then 'blue'
```
As static functions that take static inputs produce static results; *behaviour functions* that take behaviour inputs wil produce a behaviour output, ie a dynamic value that will **always** reflect the result of the function computation. In the below example, the `cycle` function will produce a behaviour that cycle between 2 colors
```
cycle(c1, c2, event) = c1 until event then cycle(c2, c1, event)
```
Note that the 2 input colors may also be dynamic behaviours obtained from another behaviour function.

in FRP, you can also take a *normal* function and transform it into a behaviour function; this operation is called *lifting*. so for example if you write
```
function sum(a, b) {
  return a + b;
}

sumB = lift(sum);



This is the simplest form of using `until`; it means that the value of color is initially `'red'`, then after the first `leftButtonDown` event becomes (and stay) `'blue'`.

Classic FRP also 

Classic FRP is precisely described by one of its creators, C. Eliott, [in this SO post](http://stackoverflow.com/questions/1028250/what-is-functional-reactive-programming):
>So, what is FRP? You could have invented it yourself. Start with these ideas:

>- Dynamic/evolving values (i.e., values "over time") are first class values in themselves. You can define them and combine them, pass them into & out of functions. I called these things "behaviors".

>- Behaviors are built up out of a few primitives, like constant (static) behaviors and time (like a clock), and then with sequential and parallel combination. n behaviors are combined by applying an n-ary function (on static values), "point-wise", i.e., continuously over time.

>- To account for discrete phenomena, have another type (family) of "events", each of which has a stream (finite or infinite) of occurrences. Each occurrence has an associated time and value.

>- To come up with the compositional vocabulary out of which all behaviors and events can be built, play with some examples. Keep deconstructing into pieces that are more general/simple.

>- So that you know you're on solid ground, give the whole model a compositional foundation, using the technique of denotational semantics, which just means that (a) each type has a corresponding simple & precise mathematical type of "meanings", and (b) each primitive and operator has a simple & precise meaning as a function of the meanings of the constituents. Never, ever mix implementation considerations into your exploration process.

>If you stick with these principles, I expect you'll get something more-or-less in the spirit of FRP.