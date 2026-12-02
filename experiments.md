
# Prompt Engineering Experiments

## Experiment 1: Zero-Shot vs Few-Shot Prompting

**Objective:** Compare prompts with and without examples.

**Input:** "The delivery was late, but the product quality was excellent."

**Zero-shot prompting:** Asked AI to classify the sentiment directly.

**Few-shot prompting:** Provided examples before asking AI to classify the sentiment.

**Observation:** Compare whether both prompts produce similar or different classifications.

## Experiment 2: Role-Based Prompting

**Objective:** Understand how assigning a role improves responses.

**Prompt:** Act as a Python tutor. Explain Python for loops to a beginner in simple English using less than 100 words.

**Observation:** Check whether the response is beginner-friendly and follows the word limit.

## Experiment 3: Structured JSON Output

**Objective:** Generate structured information using JSON.

**Student details:**
- Name: Samiksha
- Department: Computer Science
- Skill: Python
- Experience: Beginner

**Observation:** Check whether the output is valid JSON with all four fields.

## Experiment 4: AI-Assisted Debugging

**Objective:** Identify and correct a Python error.

**Error:** Cannot concatenate a string and an integer directly.

**Correction:** Convert the integer into a string using str().

**Observation:** The corrected program displays the student's name and age without the TypeError.

## Conclusion

These experiments helped me understand zero-shot prompting, few-shot prompting, role-based prompting, structured outputs, and AI-assisted debugging.
