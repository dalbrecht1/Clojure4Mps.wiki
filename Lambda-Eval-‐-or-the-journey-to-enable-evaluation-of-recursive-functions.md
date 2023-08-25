Clojure4Mps got an evaluate function for terms quite early on, but recur always posed to be a hard problem every time I intended to finally add those capacities to the behavioral code. Here are some of the ideas I pursued at some point and why they weren't possible in the end.

## The context - Why is there an evaluation at all

I started this project with the main intention to learn modeling domains in MPS. But this also happened in the context of an event with topic suggestions, hence, I more or less "ended up" with the domain being Clojure as a new programming language to get to know. Therefore, when it came to implementing a REPL in this project, I had (at least) three options of how to evaluate the terms that were typed into the editor:

![Clojure4MPS eval approach](https://github.com/dalbrecht1/Clojure4Mps/assets/133382639/115550ce-e2bd-4e46-8a1b-61af82df95ef)

* The first one was to create regular Clojure Source files using an MPS Textgen, that I added at some point in this phase, so that would have been no problem, requiring an external tool and in the end having to parse in the results would have been a bit more complicated/problematic.
* The second one would have been to generate some other language, possibly BaseLanguage, out of my models and let the underlying JVM do the evaluation, but while I want to attempt a Transformation of the models to some other language at some point, that's a hard problem on its own, as different languages use various and varying concepts to represent some behavior and there isn't necessarily a clear mapping.
* So, for these reasons and because that would also mean that I would actually have to learn some Clojure in order to create my own evaluation logic, I opted for the third way.