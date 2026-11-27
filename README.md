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
*   `e` — Marks the end of an options block (optional).

---

## Input Example

Here is an example of the DSL input text used to generate the quiz:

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

![Quiz preview 1](screenshot-1.png)
![Quiz preview 2](screenshot-2.png)
