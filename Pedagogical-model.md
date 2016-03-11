#3 submodels
* Tutor default: what the tutor does by default, e.g. a curriculum script
* Student initiative: what tutor does in response to e.g. a student question
* Tutor opportunistic: what tutor does in response to student answers that deviates from script, e.g. a misconception or a constraint violation

#Organization
Can be global (applies to all problems) and local (applies to a given problem)

At the global level we have **two** files
* Student initiative: for generic, non problem specific initiative, like generic questions, metacognitive/metacommunicative responses
* Tutor opportunistic: for generic, non problem specific opportunities, like encouragement or general misconceptions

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
    * No order
    * Enforced order
    * Order not enforced, but preferred (stoichiometry, or other cohesion-related)
* The hint order
* The hints attached to a step
* Problem introduction/closing, etc
* Step level question/answers
* Problem level question/answers

Sometimes we have problems where there are many possible solution paths. In such cases we prefer not to enumerate them all. Instead we define a single path (which can be seen as the tutor's example path in a Modeling style of instruction) and make sure that constraints are appropriate to detect errors created in other paths.

For example, consider the problem

$3/4 - x = 7/8$