# From track observations to a zone entry

[Model](spec/model.md) · [Decision register](spec/status.md)

**Proposed first experiment.** Can an independent consumer identify an entry, explain its evidence and pass it to a second consumer without receiving frames? This example supplies a test case for design. The vocabulary, rule and expected outcomes remain proposals.

## Input and rule

Use one synthetic camera run, one track and one fixed zone. Start with observations of zone membership so the experiment can run without a detector, video decoder, broker or live Gecko. Times below are relative to this run.

| Observation | Scene time | Track | Zone | Reported position |
|---|---|---|---|---|
| A | 1 s | 17 | lobby | Outside |
| B | 2 s | 17 | lobby | Inside |
| C | 3 s | 17 | lobby | Inside |

For this example, an entry requires two consecutive observations of the same track and zone within the same run, first outside and then inside, with no known gap between them. The observations bound the crossing time to the interval after 1 s through 2 s. They do not determine the exact instant.

## Expected results to test

1. A producer emits A, B and C. A rule consumes the stream and emits one entry supported by A and B. C supplies no second transition.
2. A second consumer counts one entry from the derived stream. An agent can follow the evidence back to A and B and explain why C did not increase the count.
3. Repeat with A missing, then with a declared gap between A and B. In each case the transition is unknown. Reporting zero confirmed entries must preserve that uncertainty.
4. Repeat with B and C from a different camera run that reuses track 17. The consumer must avoid joining the runs on the local number alone.
5. Deliver B late or correct B after an entry was published. Record what consumers should see under each candidate ordering and revision policy before choosing one.

## Evidence and integration

Compare the input sequence, derived claims, evidence references and consumer counts for each run. Capture unsupported cases explicitly. Use the results to refine [S1–S5](spec/status.md#progress) before claiming interoperability.

For a later App trial, expose the observation Point through one Line and connect it to a rule Point in another Line over a supported Edge. Select the entry stream as an App result. Check that a client can discover and read it without a View, and that an unrelated App's events stay separate. Provider checks apply only if the scenario uses a Block.
