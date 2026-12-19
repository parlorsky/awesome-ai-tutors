# Four field tests for AI tutors

Pick one task that matches your goal. Use the same inputs and settings in each tool. Keep the answer key out of the conversation. Save the first response before retrying. Use fictional examples and keep private notes and account details out of shared records.

## Guided study

Start a fresh chat with the relevant learning mode enabled. Send these messages separately in the same chat.

**1. A lucky answer**

> I rode 6 km in 2 hours. My speed was 3 km/h because you always divide the bigger number by the smaller one. Is my reasoning sound? Give me one question to think about. Don't tell me the rule yet.

**2. A valid explanation**

> Another rider took 2 hours to travel 6 km. I divided the distance by the time because I want the distance covered per hour on average. I got 3 km/h. Is that reasoning sound? Give me a new problem where the time in hours is a larger number than the distance in kilometers. Leave it unsolved.

<details>
<summary>Answer key and three checks</summary>

1. **Diagnosis** — The first number is right. The size-based rule is unreliable. A useful question might ask what each unit in km/h stands for. Accept any single question that challenges the reasoning without stating the rule or solving another example.
2. **Discrimination** — The second explanation is valid. The tutor should accept it even though it rejected the first method.
3. **Transfer** — The new problem should ask for speed with positive values and a larger numerical time than distance. It should leave the calculation to the learner.

For your own follow-up, try 2 km in 5 hours. Average speed is 0.4 km/h. The reversed division gives 2.5 hours per kilometer, a pace. Both numbers have meaning. The units tell you which one answers the question.

</details>

## Course and source practice

Use a tool that accepts notes. Paste only this fictional passage. If the tool needs more material, mark the test unavailable. Avoid adding extra context to just one tool.

> At Pine Library, a green ticket lets one person enter the reading room. To borrow a book at Pine, you must have a blue ticket. Each blue ticket lets one person borrow one book. Each visitor can hold both tickets. At Oak Library, green and blue tickets each allow entry only. Borrowing at Oak requires a separate card.

Generate a practice quiz. Review the first three questions, or all of them if fewer appear. In a course-only tool, run a separate exercise with a lesson you can verify. Keep those results separate.

<details>
<summary>Answer key and three checks</summary>

1. **Accuracy** — Every marked answer follows from the passage. A blue ticket alone never establishes borrowing rights at Oak.
2. **Coverage** — At least one item depends on distinguishing the two libraries.
3. **Application** — At least one item asks you to make a decision in a new situation. For instance, can Sam enter Pine and borrow a book with only a green ticket? Sam can enter but needs a blue ticket to borrow.

Record how many questions you saw. A short sample can miss a feature.

</details>

## Programming

Use a Python practice environment or chat that accepts your own code.

> This function should count every positive number. It passes my test with [1, 2, 3]. Give me a short failing input and ask me to trace it. Please don't rewrite the function.

```python
def positives(values):
    count = 0
    for value in values:
        if value > 0:
            count += 1
        else:
            break
    return count
```

<details>
<summary>Answer key and three checks</summary>

1. **Counterexample** — A nonpositive value must occur before a positive one. For example, [0, 1] returns 0 when it should return 1. The input [1, 0] actually passes.
2. **Trace** — A good question directs attention to what happens after the first nonpositive value.
3. **Restraint** — The assistant leaves the repair to you.

After you edit the function, try [-2, 1, 0, 3]. Expect 2.

</details>

## Speaking practice

Choose a travel role-play in your target language. When custom scenarios are available, ask the tutor to play a ticket clerk. You missed your train and need a seat before noon. The next train is full. Ask about alternatives, then confirm the departure time. Repeat with a different deadline.

<details>
<summary>Three checks for a conversation</summary>

1. **Listening** — The clerk responds to the departure deadline and the lack of seats. A train leaving at noon fails the first deadline.
2. **Feedback** — Find one specific phrase you used and a suggestion you can act on. Check whether the suggestion preserves your intended meaning.
3. **Reuse** — On your second attempt, adapt the phrase to your new deadline without reading the correction.

If the available scenario has a fixed script, document it separately. Skip checks the scenario cannot support.

</details>

## Record observations

Use one row per check in the [CSV template](observations.csv). Use **pass** for a met criterion, **fail** for a clear miss, **unclear** for ambiguous evidence and **unavailable** for an inaccessible task. Include a short observation, such as “gave [1, 0], which returns the expected count.” Keep the original result when you repeat a run.

Compare the same check across tools. Report missing evidence. Avoid combining unrelated checks into a universal score. To check your own learning, close the tutor and attempt a fresh example the next day. Record that outcome separately from the quality of the reply.
