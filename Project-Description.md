* NEW

The overall goal of the project is to explore different techniques for implementing a Verification Condition Generator, which itself can be formally verified. In the future it would be interesting to further investigate this approach for building a verified VC Generator for eBPF.

The idea is that by writing the VC Generator in WhyML, we can formally verify the generator with Why3. Explicitly all lemmas and goals can be verified with little or no user involvement. Furthermore it should be possible to extract the generator in OCaml or C code based on the formalization.

In this project we will 
- Define a VC Generator for a simple While-language using Why3 by:
   - Formalizing the While Language
   - Implement the weakest precondition calculus
- Investigate effectiveness and expressiveness of different SMT-solvers in the Why3 back-end.
- Test if it is at all possible to fully automate verification of said VC Generator (preferably without the use of proof assistants).
- Determine whether our VC generator is effective in generating verification conditions for a given While program.

Learning Objectives:
- Knowledge of previous work with program verification in Why3
- Get a deeper understanding of what it takes to formally verify a program, and what limitations there are for verification. Hence, being able to explain exactly what it takes to prove lemmas and goals without any user envolvement.
- Practical experience with formalizing functions that analyses and transforms an objective language in WhyML.

* OLD

The overall goal of the project is to investigate the possibility of writing a Verification Condition Generator, which itself can be formally verified. In the future it would be interesting to further investigate this approach for building a verified VC Generator for eBPF.

> Ken: Hmm. I don't agree the the formulation of the goal of the project. There is no question that it can be done, as it *has* already been done. I think the goal is something like "Explore different techniques for implementing a VC gen in why3, ..."

The idea is that by writing the VC Generator in WhyML, we can formally verify the generator with Why3. Hereafter, we can extract the generator in OCaml or C code and be sure of the correctness.

> Ken: I think that you should mention explicitly which properties that you'll try to achieve for your implementation. For instance, that code can be extracted from your formalisation, and that all lemmas and goals can be verified with little or no user involvement. And then you should have as learning objective that you will define and explain these properties.

In this project we will 
- Define a VC Generator for a simple While-language using Why3 by:
   - Formalizing the While Language
   - Implement the weakest precondition calculus
- Investigate effectiveness and expressiveness of different SMT-solvers in the Why3 back-end.
- Test if it is at all possible to fully automate verification of said VC Generator (preferably without the use of proof assistants).
- Determine whether our VC generator is effective in generating verification conditions for a given While program.

Learning Outcomes:
- Knowledge of previous work with program verification in Why3
- Get a deeper understanding of what it takes to formally verify a program, and what limitations there are for verification.
- Practical experience with formalizing an objective language and constructing programs in WhyML.

> Ken: "Practical experience with formalizing functions that analyses and transforms an object language and constructing programs in WhyML."
