Disambiguation: What vs How (Or Denotational vs Operational)
============================================
Consider the classical factorial definition
```
factorial n = 1 if n = 0
              n * factorial(n-1) otherwise
```
And now consider this implementation in pseudo code
```
factorial(n)
  acc = 1
  for i = 1 to n
    acc = acc * i
  return acc
```
The first definition is called: *declarative*, *denotational*  
The second definition is called: *imperative*, *operational*  

And so generally, there are 2 ways you can look at a software problem (or any computable problem)
- By defining relations as in mathematical functions
- By defining list of operations (algorithm) in order to answer the problem question

Speaking of FRP, the aim of this article is to define **what FRP is** and not **How FRP operates under in a certain implementation**. 

[Quoting from one of the 2 designers of FRP](http://stackoverflow.com/a/1030631)
> Personally, I like to think about what FRP means, rather than how it might be implemented. So I don't describe FRP in representation/implementation terms as Thomas K does in another answer (graphs, nodes, edges, firing, execution, etc). There are many possible implementation styles, but no implementation says what FRP is.



Classic FRP
============
Suppose we have this code
```javascript
var a = 10, 
    b = 12,
    c = a + b;
//...
onSomeEvent(function(eventData) {
  // do some computations involving eventData and the actual program state
  ...
  // update the state with the new computed values
  a = someValue;
  c = a + b;
});
```
In the imperative programming paradigm, and a context of traditional event/callback style; you usually respond to events, by doing some computations and update your program state (`a`, `b`, `c`) according to some defined rules. Put another way, the program consists of a series of state mutations in response to input events.

In a FRP system
- events are viewed as **streams** of values
- mutables variables are replaced by **behaviors**, values that vary (possibly continuously) over time (or in reaction to events)

So the above example would look something like
```javascript
// a is a behavior that starts as 10 and then switches on each occurrence of SomeEvent to a value calculated by the function given on the 2nd argument
var a = constant(10).switch(someEvent, (ev)=> ... ),
// b is a constant behavior
    b = constant(12),
// sum is function, lift apply the function **continously over time** on the behavior arguments, so the resulting behavior (here c) always reflect the sum of a and b
    c = sum.lift(a, b); 
```

Historically, FRP was designed by [Conal Elliott and Paul Hudak in 1997](http://conal.net/papers/icfp97/), and used to implement [Fran](http://conal.net/fran/) : an animation library written in Haskell.

Originally Classic FRP (term used to describe original FRP formulation), distinguishes 2 key concepts:
- `Events` are **stream of incoming values**, each value is associated with it's time of occurrence
- `Behaviors` are **dynamic values** that vary (possibly continuously) over time, a key characteristic in the classic FRP is that time is continuous.

The semantic model then defines a set of operations, called *combinators* to compose values of those types. for example the `merge` *combinator* can merge together 2 event streams to produce another stream that include all the occurrences from both 2 sources.

(Note: In the following lines `dynamic value` and `behavior` denotes the same thing)

IMO, 2 key distinguishing features in FRP from other reactive paradigms (like data-flow languages, data-binding frameworks) are:  
- **Declarative reactivity** : dynamic values can be expressed, declaratively, as reactions to events. As we'll see in the examples below, FRP push the limits of the traditional data-binding frameworks. While data-bidning can only captures non-discrete semantics, by expressing relations between stateful properties, FRP bridges the gap between discrete and continuous world, and makes it possible expressing dynamic values in terms of both discrete (events) and continuous values. 
- **composability** : combination of event streams and behaviors produces other event streams/behaviors, which in turn can be used as building block in other combination. Compare this to the traditional event/callback style, where you have to write the necessary *glue code* in order to put together different pieces of your program.

For example, the `until` *combinator* can be used to produce dynamic values in reaction to events. Observe this pseudo-code
```
color(t) = 'red' until (leftButtonDown after t) then 'blue'
```
This is the simplest form of using `until`; it means that the value of `color` at `t` is initially `'red'`, then after the first `leftButtonDown` event occurrence **after `t`** becomes (and stay) `'blue'`.

Now, let's see a more elaborated behavior, taken from the original FRP paper a color behavior that cycle between 2 colors on each button press
```
cyclicColor(t0) = 'red' until (leftButtonDown after t0) then
                  'blue' until (leftButtonDown after t1) then
                  cyclicColor(t2)
where
t1 = occurrence time of the first leftButtonDown event
t2 = occurrence time of the second leftButtonDown event
```
A key observation, here, is the recursive definition of cyclicColor behavior.

As static functions that take static inputs produce static results; *dynamic functions* that take dynamic inputs will produce a dynamic output, ie a behavior that will **always** reflect the result of the function computation. In the below example, the `cycle` function will produce a behavior that cycle between 2 colors on each event occurrence.
```
cycle(c1, c2, t) = c1(t) until (leftButtonDown after t) then cycle(c2, c1, t1)
where t1 is the time associated with the leftButtonDown occurrence
```
Note that the 2 input colors may also be dynamic values, and possibly obtained from another dynamic function. 

in FRP, you can also take a *normal* function and transform it into a behaviour function; this operation is called *lifting*. so for example if you write
```
function sum(a, b) {
  return a + b;
}

sumB = lift(sum);
```
you can apply `sumB` to any 2 (numeric) behaviors. The result will be a dynamic value that will reflect, at any instant, the sum of the 2 source behaviors.

Another powerful feature of CFRP is *temporal modularity*. The concept permits *temporal transforms* in a similar way that you achieve *spatial transforms* (2D and 3D transforms: scale, translate...) with vectorial shapes. 

To illustrate, let's define the base behavior: the time itself
```
timeB(t) = t
```
Put simply, time is the `id` function for behaviors. Now we define the `timeTransform` function
```
timeTransform(dynVal, dynTime, t) = dynVal(dynTime(t))
```
`timeTransform` take a dynamic value and a dynamic time and returns at time t, the value of the dynamic value at the transformed time: ie the value of the dynamic time at time T

For example, if animeB is an animation behavior, you can slow it by a factor of 2
```
slowedAnimeB(t) = timeTransform(animeB, timeB/2, t)
```

or you can delay it by 2000 millis (if millis is unit of time animation)
```
delayedAnimeB(t) = timeTransform(animeB, timeB-2, t)
```

There exists multiples FRP implementations in javascript, (RxJS, Bacon.js, elm); but actually they are more or less far from the semantics of the original FRP formulation.

Characteristics of the original FRP are precisely described by one of its creators, C. Eliott, [in this SO post](http://stackoverflow.com/questions/1028250/what-is-functional-reactive-programming):
>So, what is FRP? You could have invented it yourself. Start with these ideas:

>- Dynamic/evolving values (i.e., values "over time") are first class values in themselves. You can define them and combine them, pass them into & out of functions. I called these things "behaviors".

>- Behaviors are built up out of a few primitives, like constant (static) behaviors and time (like a clock), and then with sequential and parallel combination. n behaviors are combined by applying an n-ary function (on static values), "point-wise", i.e., continuously over time.

>- To account for discrete phenomena, have another type (family) of "events", each of which has a stream (finite or infinite) of occurrences. Each occurrence has an associated time and value.

>- To come up with the compositional vocabulary out of which all behaviors and events can be built, play with some examples. Keep deconstructing into pieces that are more general/simple.

>- So that you know you're on solid ground, give the whole model a compositional foundation, using the technique of denotational semantics, which just means that (a) each type has a corresponding simple & precise mathematical type of "meanings", and (b) each primitive and operator has a simple & precise meaning as a function of the meanings of the constituents. Never, ever mix implementation considerations into your exploration process.

>If you stick with these principles, I expect you'll get something more-or-less in the spirit of FRP.