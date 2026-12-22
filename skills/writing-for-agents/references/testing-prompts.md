# Testing Prompts

Test LLM prompts with a unit-test-style workflow. A pass rate is honest only while the prompt remains independent of the samples on which it is scored.

## 1. NEVER hard-code individual cases into prompts

Do not hard-code the shape of a specific incident just to make one test case pass: the risk of overfitting is far more dangerous than a single sample failure.

Accept that LLM tests can never reach a 100% pass rate. Failures typically reflect the model's limits rather than the prompt. If test cases keep failing, upgrade the model instead of overfitting the prompt.

Tune the prompt only when doing so improves many test cases across multiple clusters.

## 2. Split test cases into evaluation and test sets (no data leakage)

To pursue a better pass rate, tune *only on the evaluation set*, NEVER on the test set.

**Why:** The test set MUST remain held out so that its pass rate stays an honest measure, not a benchmaxxing target. If you exhaust both the evaluation and test sets through benchmaxxing, there is no way to determine whether a high pass rate reflects overfitting or genuine prompt quality.

A severe drop in pass rate from the evaluation set to the test set signals overfitting → re-derive a minimal prompt from first principles instead of benchmaxxing through prompt tuning.

## 3. Avoid clustering similar samples across evaluation and test sets

For example, "Order a bottle of tea" and "Buy a cup of tea" are clustered samples. If you hard-code "tea" into the prompt to fit the first in the evaluation set, the second may also pass in the test set, which compromises the test set.
