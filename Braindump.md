This page is to hold data that I want to turn into new pages.


## Class notes

A growing list of my quick takeaways from consuming information out there.

### Thinking clearly about software design - "Venks" Venkataramanan Subramanian

https://www.youtube.com/watch?v=tUcbxodJOJ0

* Think about a mental model between the domain and the design
* `architecture -> high-level design -> low-level design -> code` is for humans; implementing more towards the left is thinking further in the future
* configuration and standardization are on two ends of a spectrum; config prioritizes effectiveness; standardization prioritizes efficiency; swiss army knife = standardization; set of kitchen utensils + toolbox = configuration
* abstractions: tech agnostic? over/under-specify? correct specification is at a level that will help you swap components when you need to - set up boundaries around where you think your software will need to evolve; size them such that swapping out isn't a massive project, but also such that swapping out has a tangible effect (you don't want to swap out 10 components to get value).
* one/two way door distinction only makes sense with a time-frame. some one-way doors can become two way doors if we tweak the solution.
* tenets: I agree with basically everything he says; no new notes.
* 4 layer service pattern: layer 1: handle request. layer2/3, business logic using only internal constructs. layer 4: adapter to dependencies