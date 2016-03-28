#3 submodels
* Tutor default: what the tutor does by default, e.g. a curriculum script
* Student initiative: what tutor does in response to e.g. a student question
* Tutor opportunistic: what tutor does in response to student answers that deviates from script, e.g. a misconception or a constraint violation

#Organization
Can be global (applies to all problems) and local (applies to a given problem)

At the global level we want to capture structure that would otherwise be duplicated across all problem files. We have at least **two** files, and **maybe three**
* Student initiative: for generic, non problem specific initiative, like generic questions, metacognitive/metacommunicative responses
* Tutor opportunistic: for generic, non problem specific opportunities, like encouragement or general misconceptions
* Tutor default: may describe general structures that apply across all problems, such as a canonical hint sequence (may be empty/not exist)

At the local level we have **one file for every problem** that has the following sections
* Tutor default: this is the core location of all default behavior
* Student initiative: this is for responses to problem-specific student questions
* Tutor opportunistic: this is for problem-specific misconceptions with specific remediation or constraint violations with specific remediation.

#Model structure/notation
Current idea is that each pedagogical model defines responses to "events" in as stateful a way as needed.
Events could be:
* Student submits an utterance (by typing or speaking)
* Student presses backspace key (to revise an answer)
* Timeout expires before student responds
* Student presses button on interface (help button, answer submission)
* Student types text into one of multiple fields on interface (e.g. multi step equation)

The local model should define
* The steps in the problem solution
* The solution itself 
* Ordering constraints on the steps
    * No order - all
    * No order - choose 1
    * Enforced order
    * Order not enforced, but preferred (stoichiometry, or other cohesion-related)
* The hint order
* The hints attached to a step
* Problem introduction/closing, etc
* Step level question/answers
* Problem level question/answers

Sometimes we have problems where there are many possible solution paths. In such cases we prefer not to enumerate them all. Instead we define a single path (which can be seen as the tutor's example path in a Modeling style of instruction) and make sure that constraints are appropriate to detect errors created in other paths.

For example, consider the problem

3/4 - x = 7/8

There are two obvious solution paths

###Combine terms first
-x = 7/8 - 3/4

-x = 7/8 - 6/8

-x = 1/8

###Convert fractions first
8 ( 3/4 - x ) = 8 ( 7/8 )

8 ( 3/4 ) - 8x = 8 ( 7/8 )

6 - 8x = 7

-8x = 1

x = -1/8

###Summary
The point is that, as in the case of math, there are some problem domains that are essentially state spaces where there are multiple legal paths from the problem origin to the solution. It is impractical to enumerate them all. Instead it makes more sense to have (at least) one canned answer and a model of whether a step application violates a constraint. Going beyond this would require having a model that can dynamically generate paths between the current state and the solution (a runnable model). Here we are going to avoid that because

* It is not clear it is absolutely necessary from a pedagogical perspective (cf learning from examples)
* It would require a substantial investment of time/code resources

# KCs

?Should be discriminated union (type for each KC)?
Payload is description
At runtime add list of {datetime, mastery}