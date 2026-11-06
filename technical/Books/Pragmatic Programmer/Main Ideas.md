
"Kaizen" - Japanese for the concept of continuously making small improvements

pragmatic = U {contextual, responsible, learning, communication} = effective.

Broken Window Theory 
- the first broken window left un-mended suddenly gives rise to many more and many worse things
- keep out small stuff to keep out big stuff
- this and kaizen too so relevant to the rest of life as well

Knowledge Portfolio
- invest regularly (read! and learn! habits)
- cross-pollination is good for you

Just generally refine your communication style 

**DRY - don't repeat yourself.** one source of truth, and generate the others from that if you need it elsewhere. no copies. active process, never one-time conversion. 
- especially in comments, outdated comments are worse than no comments.
- related to db normalization from 411 actually
- minimize duplication

**Orthogonality - decouple independent components** with well-defined purposes. comes back to the idea of interfaces and establishing a contractual guarantee of functionality
- does an implementation change in one place force a change elsewhere? 
- hooks and middleware are examples of this, i.e. functionality for checking perms
- minimize interdependency

Nothing is more dangerous than an idea if it’s the only one you have. this is funny

Prototyping = the intelligence gathering before firing a tracer bullet, very disposable and self contained, made to answer a narrow set of questions. Tracer code = lean but complete code, forms a framework that things are added to. Never disposed

SWIG lets you call C/C++ functions directly from python or other higher level langs. very cool

why are they talking about context free grammars lol. pretty funny I can't imaging writing one out and making a mini language, isn't this what pseudocode is for?? not lean at all 

estimating is essentially important to enact amdahl's law both for systems and processes

code generators is curious, like actual ones not LLMs. is the best example db schema generation for backend language?

**DBC (design by contract)** is very true. verification is just more difficult now. this in turn is maybe because of time needed to specify guarantees to chance of error to magnitude of error ratios. 
- goes hand in hand with abstraction

assertions = my code messed something up. 
error catching = the outside world messed something up and gave it to my correct code. 
- exceptions are a method for error handling, better if very deep or is genuinely exceptional like very strange 

RAII is a strong version of start what you finish
- loved learning RAII it is intuitive and clicked well for me, but the book doesn't talk ab it
- I think this is likely true of many other parts of it as well, many concepts exist at further technical levels but this is language-agnostic and about concepts 


stopped at p156 nest allocations