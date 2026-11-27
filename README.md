# Quiz Generator (DSL to HTML/JS)

## Task Description

The goal of this task is to create a module for generating an HTML + JavaScript quiz form based on a specific Domain Specific Language (DSL) text format. 

The module parses a plain text description of a quiz and dynamically renders an interactive web form. The form supports three types of questions: single-choice (radio buttons), multiple-choice (checkboxes), and text input.

### DSL Syntax Rules

The input text follows these strict rules:
*   `Title <text>` — Sets the browser tab title.
*   `H1 <text>` — Sets the main heading visible on the page.
*   `Style <css>` — Applies CSS styles (default is used if omitted).
*   `? <question text> <type>` — Starts a new question. The type can be:
    *   `r` — single choice (radio).
    *   `c` — multiple choice (checkbox).
    *   `t` — text input.
*   `- <option text> +` — Defines an answer option. The `+` sign at the end marks the correct answer.
*   `_ <correct text>` — Defines the correct answer for a text input question (`t`).
*   `e` — Marks the end of an options block.

---

## Input Example

Here is a example of the DSL input text used to generate the quiz:

```text
Title My title
H1 Super Test

? 2+2= r
- 4 +
- 5
- 6 e

? Second question c
- A
- B +
- C +e

? Text question t
_ My answer

```
## Output Example

The module parses the DSL and generates an interactive HTML form. Below is a simplified structure of the generated HTML for the first question:

```html
<h1>Super Test</h1>
<form id="quiz-form">
    <!-- Question 1: Single Choice (r) -->
    <div class="question-card">
        <div class="question-title">1. 2+2=</div>
        <label><input type="radio" name="q0" value="0"> 4</label>
        <label><input type="radio" name="q0" value="1"> 5</label>
        <label><input type="radio" name="q0" value="2"> 6</label>
    </div>

    <!-- Question 2: Multiple Choice (c) -->
    <div class="question-card">
        <div class="question-title">2. Second question</div>
        <label><input type="checkbox" name="q1" value="0"> A</label>
        <label><input type="checkbox" name="q1" value="1"> B</label>
        <label><input type="checkbox" name="q1" value="2"> C</label>
    </div>

    <!-- Question 3: Text Input (t) -->
    <div class="question-card">
        <div class="question-title">3. Text question</div>
        <input type="text" name="q2" placeholder="Enter your answer...">
    </div>

    <button type="button" class="btn-submit" onclick="checkQuiz()">Проверить ответы</button>
</form>
```
![Quiz preview 1](screenshot-1.png)
![Quiz preview 2](screenshot-2.png)
