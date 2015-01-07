The aim of this is to allow more elaborate experimental designs within PsychoPy Builder without having to resort (so often) to writing code.

## Goals:

1. Allow greater flexibility in randomisation of trials. Ultimately allow users to see that they can create their own very arbitrary methods to control trials (by exposing them to the code that will be used).

2. Allow a subset of trials to be run (and potentially then continued)

## Suggested (independent) adjustments:

1. add a 'weights' to conditions file importing. Could also be weight=0 to prevent a condition from running.

2. add a Variable Component to Builder allowing users to create variables without code and have these automatically stored in the data files (based on a check-box control defaulting to True)

3. add more controls to the Loop dialog:
 * <s>start creating the conditions with a choice of a file or a variable</s>
 * allow blocking of conditions using certain keys in the dictionary (Hard to implement currently. Will require work inside data.TrialHandler, not just in the Builder code)
 * add a means to abort the loop based on some (similar to the Stop parameters of regular components, using time, rep or condition code)
 * a means to write custom code, based on the current GUI settings, to allow fine-grained control of the conditions/randomization

4. add to the Flow the option of reusing a loop (like inserting a Routine the button could bring up existing loop names or "(new)" and set whether that loop should "restart" or "continue".

Discussed in depth here:
https://groups.google.com/forum/#!topic/psychopy-dev/6VIYvwtE8qo/discussion