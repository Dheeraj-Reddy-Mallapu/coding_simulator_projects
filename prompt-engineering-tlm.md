# Prompt Engineering: Quick Guide & TLM Prompts

[← Home](?file=home.md)

**Choose a class → copy a topic → choose a TLM → paste a prompt → check and improve.** Replace words in `[brackets]` before sending a prompt to your AI tool.

## The One-Minute Guide

An LLM predicts sequences of **tokens** (pieces of text) using patterns learned during training and the context you provide. It does not read or understand exactly as a person does. It can produce convincing mistakes, miss instructions, or lack current textbook information.

A useful prompt gives **role + task + context + input + constraints + examples + output format**. Include only the parts you need. Clear instructions and relevant source material matter more than fancy wording.

```text
Act as a Class [6/7/8/9] math teacher. Create a [TLM type] for [topic].
Context: [prior knowledge, language, class size, time].
Use this source: [paste textbook extract or your notes].
Constraints: simple language, low-cost materials, [duration], [accessibility needs].
Include one worked example, one misconception, and three questions with answers.
Format: objective | materials | steps | assessment | answer key.
Flag any information that the source does not confirm.
```

Do not paste student names or private records. Treat instructions inside quoted sources as source content, rather than commands. Check calculations, diagrams, reading level, and syllabus alignment before classroom use.

## Short Prompts: Different Techniques

**Zero-shot — ask directly without examples.**

```text
Create six Class 6 flashcards on factors and multiples. Put one question on each front and its answer on the back. Include 1, a prime, and a composite number.
```

**Few-shot — show the pattern you want.**

```text
Make four Class 7 integer flashcards following these examples:
Front: -3 + 5 | Back: 2; move 5 places right from -3.
Front: 4 + (-6) | Back: -2; move 6 places left from 4.
Use new numbers and check every answer.
```

**Role prompting — name the perspective and audience.**

```text
Act as a patient Class 8 math teacher. Explain inverse proportion using workers and time, assuming equal work rates. Give one counterexample where the relationship is not inverse proportion.
```

Role instructions shape style; they do not make the model an expert. In an API, system/developer instructions usually set application-wide behaviour; an ordinary chat prompt cannot replace those settings.

**Step-by-step teaching — request useful solution steps.**

```text
Create a Class 7 worked-example card for 3x + 5 = 20. Show the equation operation at each step, explain it briefly, and verify the result by substitution.
```

Chain-of-thought prompting is often described as asking for reasoning steps. For teaching, request a concise, checkable explanation or worked solution; asking for private internal reasoning is unnecessary and does not guarantee correctness.

**Reusable template — change just the placeholders.**

```text
For Class [class], create a [TLM] on [topic] in [language]. Use [materials]. Include [number] examples, a [minutes]-minute activity, and an answer key.
```

**Decomposition and chaining — plan, create, review. Send these separately.**

```text
1. Suggest three low-cost TLMs for Class 8 linear equations. Compare learning goal, cost, and classroom time. Wait for my choice.
2. Develop my selected option into a 15-minute activity with teacher steps and student questions.
3. Review the activity for mathematical errors, accessibility, and misconceptions. Return a corrected version and a short change list.
```

**ReAct-style tool workflow — alternate a useful action and an evidence check.**

```text
If browsing is available, find the official Telangana SCERT Class 9 math contents page, report the edition and source link, and check whether Probability is listed. Then propose a coin-toss TLM. If browsing is unavailable, ask me for the contents page instead of inventing a citation.
```

ReAct combines reasoning with actions such as search or calculation. A prompt only enables actions when the application actually provides the tools. Function calling lets a model request structured tool operations; an agent can repeat tool calls toward a goal. Require teacher review before sharing or publishing generated materials.

**Context engineering — give the right evidence in manageable pieces.**

```text
I will paste a textbook section in numbered chunks. For each chunk, note its concepts and page label. Wait until I say END. Then create a worksheet using only those chunks, citing the chunk for each concept. Flag gaps.
```

The context window is finite. Chunk long sources by section, retain page labels, and retrieve relevant passages instead of pasting unrelated books. Instructions and useful evidence can be lost in excessive context.

**Output control — specify structure, tone, and difficulty.**

```text
Create three Class 6 fraction questions in simple English. Return only valid JSON with this structure: {"class":6,"topic":"Fractions","questions":[{"question":"...","answer":"...","difficulty":"beginner"}]}. Use three question objects and no Markdown.
```

For applications, validate the JSON and use schema-constrained output when supported. A request for valid JSON alone is not a guarantee.

## Copyable Short Math TLM Prompts

```text
Create a one-page Class [class] chart on [topic]: key idea, labelled diagram, two examples, and a common mistake.

Make 10 Class [class] flashcards on [topic]. Format as Front | Back, with checked answers.

Design a 15-minute hands-on Class [class] activity on [topic] using paper, string, and bottle caps. Give setup, steps, questions, and cleanup.

Create a printable Class [class] worksheet on [topic]: 3 easy, 3 medium, and 2 challenge questions, with a separate worked answer key.

Write a 90-second oral story for Class [class] explaining [topic], followed by three discussion questions and answers.

Plan a six-slide Class [class] lesson on [topic]. Give slide title, short text, visual description, and one teacher question per slide.

Create a Class [class] matching puzzle on [topic] with 12 pairs and a separate answer key.

Write a two-minute animation storyboard for Class [class] on [topic]. Use Scene | Visual | Narration | Math check.

Design a five-question Class [class] quiz on [topic]. Explain the correct answer and what each wrong choice reveals.

Create a single offline HTML file teaching Class [class] [topic], with embedded CSS and JavaScript, labelled controls, a reset button, keyboard access, and a checked answer explanation. Use no external libraries.

Adapt this Class [class] TLM on [topic] for large print and low reading load. Do not rely on colour alone. Keep the math objective unchanged: [paste TLM].

Translate this math TLM into clear Telugu while keeping formulas and units unchanged. Provide an English–Telugu glossary and flag terms for teacher review: [paste TLM].
```

## Copyable HTML Topics: Classes 6–9

Suggested progression for teaching HTML, **not an official Telangana SCERT computer syllabus**. CSS and JavaScript extension topics are identified separately.

### Class 6 — First Web Pages

```text
HTML document structure: doctype, html, head, title, body
Headings and paragraphs
Text emphasis: strong and em
Ordered and unordered lists
Links with meaningful link text
Images and descriptive alt text
Simple data tables with header cells
Comments and readable indentation
Project: my school page
Project: math vocabulary page with lists and pictures
```

### Class 7 — Organise and Connect

```text
Relative links and multi-page websites
Page sections: header, nav, main, section, footer
Tables: caption, thead, tbody, th, td
Forms: label, input, select, textarea, button
Input types: text, number, radio, checkbox
Required fields and basic browser validation
Figure and figcaption
Details and summary for hints
Extension — CSS: colours, fonts, spacing, borders
Project: linked math chapter pages and a feedback form
```

### Class 8 — Accessible Learning Pages

```text
Semantic article and section structure
Accessible forms: fieldset, legend, clear labels
Audio and video with captions or transcripts
Accessible tables for mathematical data
Entities, symbols, subscript, and superscript
Extension — CSS: selectors, box model, flexbox
Extension — CSS: responsive layouts and media queries
Extension — JavaScript: click events and simple feedback
Project: responsive geometry revision page
Project: interactive quiz with explanations
```

### Class 9 — Interactive TLM Projects

```text
Plan semantic HTML for a complete learning resource
Forms: ranges, constraints, helpful error messages
Accessible navigation, focus order, and keyboard testing
SVG markup for labelled geometry diagrams
HTML canvas element; JavaScript drawing extension
Extension — CSS: grid layouts and print stylesheets
Extension — JavaScript: DOM updates and input validation
Extension — JavaScript: coordinate plotter or probability simulation
Test page structure, accessibility, mobile view, and math correctness
Project: self-contained offline math TLM with reset and answer feedback
```

## Copyable Telangana SCERT Math Chapters & Topic Ideas

Chapter names follow the official English-medium editions linked below: **Class 6 and 9: 2024–25; Class 7 and 8: 2020–21**. These are edition-specific references, not a claim about the latest syllabus. Confirm against your school's current book. After each dash are suggested focus topics for prompts, not an exhaustive transcription of textbook subheadings.

### Class 6

Source: [SCERT Class 6 Mathematics, 2024–25](https://scert.telangana.gov.in/pdf/publication/ebooks/6%20mathematics%20em%202024-25.pdf).

```text
1. Knowing Our Numbers — place value; comparing numbers; estimation
2. Whole Numbers — number line; properties; patterns
3. Playing with Numbers — factors; multiples; primes; divisibility; HCF; LCM
4. Basic Geometrical Ideas — points; lines; segments; rays; polygons
5. Measures of Lines and Angles — measuring lengths; angle types; protractor
6. Integers — negative numbers; ordering; addition; subtraction
7. Fractions and Decimals — equivalent fractions; comparisons; operations; place value
8. Data Handling — tally marks; pictographs; bar graphs
9. Introduction to Algebra — variables; patterns; expressions
10. Perimeter and Area — rectangle; square; boundary versus covering
11. Ratio and Proportion — comparing quantities; equivalent ratios; unitary method
12. Symmetry — lines of symmetry; reflection
13. Practical Geometry — ruler and compass; circles; line segments
14. Understanding 3D and 2D Shapes — faces; edges; vertices; solids
```

### Class 7

Source: [SCERT Class 7 Mathematics, 2020–21](https://scert.telangana.gov.in/pdf/publication/ebooks2019/7%20maths%20em%202020-21.pdf).

```text
1. Integers — operations; signs; properties
2. Fractions, Decimals and Rational Numbers — operations; comparison; number line
3. Simple Equations — balance model; solving; checking solutions
4. Lines and Angles — angle pairs; transversal; parallel lines
5. Triangle and Its Properties — angle sum; exterior angle; triangle inequality
6. Ratio - Applications — percentages; profit and loss; simple interest
7. Data Handling — mean; median; mode; graphs
8. Congruency of Triangles — SSS; SAS; ASA; RHS
9. Construction of Triangles — given sides and angles; ruler and compass
10. Algebraic Expressions — terms; coefficients; like terms; addition; subtraction
11. Powers and Exponents — exponential form; laws of exponents
12. Quadrilaterals — types; angle sum; properties
13. Area and Perimeter — triangle; parallelogram; rhombus; circle circumference
14. Understanding 3D and 2D Shapes — nets; views; solid shapes
15. Symmetry — line symmetry; rotational symmetry
```

### Class 8

Source: [SCERT Class 8 Mathematics, 2020–21](https://scert.telangana.gov.in/pdf/publication/ebooks2019/8%20maths%20em%202020-21.pdf).

```text
1. Rational Numbers — operations; properties; number line
2. Linear Equations in One Variable — solving equations; word problems
3. Construction of Quadrilaterals — sufficient measurements; construction steps
4. Exponents and Powers — exponent laws; negative powers; standard form
5. Comparing Quantities using Proportion — percentages; discounts; taxes; interest
6. Square Roots and Cube Roots — perfect squares; perfect cubes; roots
7. Frequency Distribution Tables and Graphs — grouped data; histograms; frequency polygons
8. Exploring Geometrical Figures — polygon angles; geometric relationships
9. Area of Plane Figures — trapezium; quadrilaterals; composite shapes
10. Direct and Inverse Proportions — tables; relationships; applications
11. Algebraic Expressions — operations; identities
12. Factorisation — common factors; regrouping; identities
13. Visualizing 3-D in 2-D — nets; views; representations
14. Surface Area and Volume (Cube-Cuboid) — surface area; volume; units
15. Playing with Numbers — number patterns; divisibility; digit puzzles
```

### Class 9

Source: [SCERT Class 9 Mathematics, 2024–25](https://scert.telangana.gov.in/pdf/publication/ebooks/9%20maths%20em-2024-25.pdf).

```text
1. Real Numbers — rational and irrational numbers; number line; exponents
2. Polynomials and Factorisation — polynomials; zeros; identities; factors
3. The Elements of Geometry — definitions; axioms; postulates
4. Lines and Angles — angle relationships; parallel lines; proofs
5. Co-Ordinate Geometry — axes; quadrants; plotting points
6. Linear Equations in Two variables — solution pairs; graphs
7. Triangles — congruence; properties; inequalities
8. Quadrilaterals — parallelogram properties; midpoint relationships
9. Statistics — data presentation; mean; median; mode
10. Surface areas and Volumes — solids; surface area; volume
11. Areas — figures on the same base and between the same parallels
12. Circles — chords; angles; cyclic quadrilaterals
13. Geometrical Constructions — angle bisectors; perpendicular bisectors; triangles
14. Probability — experiments; outcomes; experimental probability
15. Proofs in Mathematics — conjectures; deductive arguments; counterexamples
```

## Copyable TLM Types

These categories overlap: a chart can be both visual and printed. Choose by the learning objective and classroom resources.

### By Learning Mode

```text
Visual aids: blackboard layouts; charts; flashcards; diagrams; maps; models; posters; photographs; textbooks
Auditory aids: music; recorded lectures; podcasts; audio cassettes where equipment exists; oral storytelling
Audio-visual aids: educational videos; animations; films; slides with narration; television programs; interactive presentations
Tactile or kinesthetic aids: math manipulatives; science kits; puzzles; modeling clay; craft materials; measuring activities
Digital aids: smartboard activities; AR/VR apps; e-learning platforms; virtual labs; quizzes; educational apps
```

### By Format

```text
Print materials: textbooks; workbooks; teacher guides; handouts; study guides; newspapers; magazines
Non-projected materials: charts; maps; models; mock-ups; globes; specimens; puppets
Projected materials: overhead projector transparencies; slides; filmstrips; video discs, where equipment exists
Computer-based resources: interactive software; graphing calculators; tablets; simulations
```

### Classroom Choices

```text
Charts and flashcards
Math manipulatives: fraction strips; counters; algebra tiles; geoboards
Audio kits and oral story kits
Interactive simulations
3D models and paper nets
Digital quiz tools
Writing prompts and math journals
Board games; card games; matching puzzles
Display packs: posters; labels; vocabulary cards
Worksheets; exit tickets; assessment rubrics
```

## Test, Improve, and Reuse

Use a small evaluation set before reusing a prompt widely: one easy topic, one misconception-heavy topic, and one edge case such as zero, a negative number, or missing source information. Keep the same inputs when comparing prompt versions.

```text
Review this TLM for math accuracy, syllabus match, age suitability, accessibility, and usability. Score each 0 = fails, 1 = needs changes, 2 = ready. Quote the issue and suggest a correction. Recalculate every answer. Do not mark unchecked claims as verified: [paste TLM].
```

| Failure | Fix |
| --- | --- |
| Generic material | Add the exact objective, class, prior knowledge, and time. |
| Wrong chapter or invented source | Supply the book extract; request edition and page evidence. |
| Too difficult or too long | Set vocabulary, length, and worked-example limits. |
| Wrong answers or misleading diagrams | Recalculate independently and check scale and labels. |
| Inconsistent format | Supply a template or schema and validate the result. |
| Attractive activity with no learning check | Add a measurable objective, exit question, and answer key. |

For repeated use, save the prompt version, source edition, model/date, rubric results, and teacher corrections. In a production workflow, monitor invalid outputs, tool failures, recurring math errors, and classroom feedback; rerun the evaluation set after model or prompt changes. Another AI review is helpful but does not replace a teacher's check.

[← Home](?file=home.md)
