---
layout: home
---

## Learning Outcomes

Upon successful completion of this course, students will be able to:

- explain how blockchain work internally
- explain different consensus mechanisms such as Proof of Authority, Proof of Work and Proof of Stake
- compare the different blockchain designs
- write and debug blockchain code
- write and debug smart contract applications on EVM blockchains
- understand the current challenges of blockchain technologies such as scalability, interoperability and privacy

## Prerequisite

Since this course requires a good understanding of web development, CSCC09 is a prerequisite.

## Course Staff

We encourage you to post questions regarding course materials and projects on Slack. However, if you need extended support, the course staff will hold office hours.

<div class="grid">
    <div class="hrow row">
        <div class="hcolumn column3"></div>
        <div class="column3">Office Hours</div>
        <div class="column3">Location</div>
        <div class="column3">Contact</div>
    </div>
    <div class="row">
        <div class="hcolumn column3">Thierry Sans</div>
        <div class="column3">{{site.data.settings.instructor.hours}}</div>
        <div class="column3">{{site.data.settings.instructor.location}}</div>
        <div class="column3">{{site.data.settings.instructor.contact}}</div>
    </div>
    <!--div class="row">
        <div class="hcolumn column3">David Liu</div>
        <div class="column3">TBD</div>
        <div class="column3"></div>
        <div class="column3">Slack only (no email)</div>
    </div-->
    {% for a in site.data.settings.assistants %}
    <div class="row">
        <div class="hcolumn column3">{{a.name}}</div>
        <div class="column3">{{a.hours}}</div>
        <div class="column3">{{a.location}}</div>
        <div class="column3">Slack only (no email)</div>
    </div>
    {% endfor %}
</div>

## Course Timing

<div class="grid">
    <div class="hrow row">
        <div class="hcolumn column3"></div>
        <div class="column3">Time</div>
        <div class="column3">Location</div>
    </div>
    {% for t in site.data.settings.timings %}
    <div class="row">
        <div class="hcolumn column3">{{t.section}}</div>
        <div class="column3">{{t.time}}</div>
        <div class="column3">{{t.location}}</div>
    </div>
    {% endfor %}
</div>

## Course Information

- The [course website]({{site.data.settings.website}}) and its [Github repository]({{site.data.settings.github}})

	One of the nice things about using Github for the course website is that you can contribute to the course website. If you see something on the course website that should be fixed, or want to improve the UI, please feel free to submit a pull request. 

- [The Piazza Discussion Board]({{ site.data.settings.piazza }})

	The discussion board is the best place to ask technical questions, and general questions about the course, assignments and projects. For personal issues, please use instructor's private channel. I try to respond by the end of the next day. However, due to volume, it may take longer, especially on weekends.

## Marking Scheme

The numeric marks of the projects and final exam will be used to compute a composite numeric score that will determine your final letter grade for the course. The weighting of course work is set as:

<div class="grid">
    <div class="hrow row">
        <div class="hcolumn column4"></div>
        <div class="column4">Weight</div>
    </div>
    <div class="row">
        <div class="hcolumn column4">Assignments</div>
        <div class="column4">45% (3 assignments, 15% each)</div>
    </div>
    <div class="row">
        <div class="hcolumn column4">Project</div>
        <div class="column4">30%</div>
    </div>
    <div class="row">
        <div class="hcolumn column4">Final Exam</div>
        <div class="column4">25%</div>
    </div>
</div>

## Submission and Grading Policy

### Individual and team submissions

Each assignment and the final project will have a handout specifying which tasks are individual and which you may complete as a team. **Work independently unless the handout explicitly permits collaboration.** If a handout allows teamwork on the implementation but requires individual written answers, design and write those answers on your own.

Submit your source code and all required files to the designated Classroom 50 repository on Github. Only the final commit pushed by the applicable deadline will be graded. Check that a fresh checkout builds and runs. **Your submission may receive a mark of zero if the teaching staff cannot get any part of it to work.**

Use your own GitHub account for your commits. For team submissions only, maintain a short `CONTRIBUTIONS.md` file describing each member's contributions and any work done together. Include design, pair programming, testing, debugging, and code review, even when only one person committed the changes. Before submitting, each member must review the shared work and confirm that the file accurately describes their contributions.

### Individual assessment

For individual work, you must be able to explain your solution, justify your design decisions, and independently modify and debug your code.

For team work, you must understand the overall design, how the components interact, and why the team made its main design decisions. You must also be able to explain, modify, and debug the code you wrote or developed jointly.

Team members normally receive the same mark for shared work. The instructor may assign different marks based on individual contributions and demonstrated understanding. The teaching staff will consider the contribution statement and repository history together. Commit counts alone do not determine your mark.

For any assignment or the final project, the instructor may ask you to explain your work individually, walk through the code, or demonstrate a small change as part of the assessment.

### Deadlines and re-mark requests

Each student has **four late days** to use in whole-day increments across the three assignments. For an individual submission, late days come from your own balance. For a team submission, each late day uses one day from every member's balance. A team may use only as many days as the member with the fewest remaining days has available.

**No late submissions are accepted for the final project.** Assignments submitted after the available late days have been used will not be accepted. No make-up work is offered for missed or poorly completed work.

If an emergency prevents you from completing coursework or attending an exam, contact the instructor immediately.

To request a re-mark, contact your TA **within one week** of receiving your mark. Identify the specific grading error or rubric criterion you are questioning and explain why you believe it should be reconsidered.

## AI Policy

You may use AI tools to help you understand blockchain concepts, development tools, and error messages. **Unless the handout explicitly permits it, you may not use AI to design your solution, generate code, or write any part of your submission.** This policy applies to individual and team work, including the final project.

### Permitted uses

You may ask AI tools to:

- Explain consensus mechanisms, transaction validation, smart contracts, or the Ethereum Virtual Machine (EVM).
- Explain documentation, Solidity syntax, compiler errors, transaction reverts, or test output.
- Suggest debugging strategies, properties to check, or test ideas.
- Review code you have written and ask questions that help you identify problems yourself.

For example, you may ask “What does it mean when a transaction reverts?” or “How can I inspect the events emitted by a smart contract?”

### Prohibited uses

Unless the handout explicitly permits it, you may not use AI tools to:

- Turn assignment requirements into a solution design, algorithm, or pseudocode.
- Generate, complete, rewrite, or refactor code, including smart contracts, tests, and deployment scripts.
- Identify a bug and supply the fix for you.
- Draft written answers, reports, or explanations of your design.

For example, you may not ask “Implement the block validation function for this assignment” or “Rewrite my contract so that it passes these tests.” Understanding or rewriting an AI-generated solution does not make it permissible.

Disable AI autocomplete when working on code for which AI generation is prohibited. Conventional editor features such as variable and function name completion are permitted. Coding agents may provide the learning support described above in read-only mode. They may not generate or edit your solution unless the handout expressly allows it.

### Exceptions and disclosure

If a handout permits AI use for a specific task, that permission applies only to that task. Clearly identify any permitted AI-generated code in source comments, even if you modified it. Identify any permitted AI-generated text in the accompanying document. State which tool you used and what it produced. You remain responsible for checking and explaining everything you submit.

If you are unsure whether a particular use is permitted, ask the teaching staff before using the tool.

## Academic Integrity

You are expected to comply with the University's [Code of Behaviour on Academic Matters](https://governingcouncil.utoronto.ca/secretariat/policies/code-behaviour-academic-matters-0) and the AI Policy above.

### Collaboration and outside assistance

You may discuss general course concepts, clarify requirements, and troubleshoot the development environment with other students. Beyond these discussions, the following rules apply:

- **Individual tasks.** Work out your own design, write your own code and answers, and debug your own implementation. These rules apply even when you work with the same students on a team task elsewhere in the course.
- **Team tasks.** You may design, implement, test, and debug the solution together within your assigned team. Do not exchange solution designs, code, or written answers with other teams.

Use the course discussion board or office hours for help with your solution. Share solution details only privately with the teaching staff or, for shared tasks, with your teammates. Apart from the AI uses permitted above, do not seek solution-specific assistance on external websites, in public forums, or in unauthorized private chats.

Do not consult existing solutions to the assignments or final project. Do not publish your solutions, even after the course ends.

If a handout permits code snippets from the web, cite the source in a code comment for any snippet longer than five lines, even if you modify it. Do not reuse snippets longer than 25 lines. Citing a source does not authorize its use.

### Individual responsibility for team submissions

**A teammate's violation does not automatically make you responsible for that violation.** Your involvement will be considered individually, including what you knew or reasonably should have known and whether you helped commit or conceal the violation.

If you have reason to believe that a teammate's contribution violates course policy, contact the instructor privately as soon as possible, preferably before the deadline. If you discover the issue after submission, contact the instructor promptly. Explain what you observed. You do not need to investigate your teammate or prove that a violation occurred.

### Assessment and suspected misconduct

The teaching staff may use code and text analysis tools to compare submissions with current and past coursework and publicly available material. Suspected offences will be handled under the University's Code of Behaviour on Academic Matters.

If a teammate's conduct prevents a fair assessment of your work, the instructor may assess your contributions separately through a code walkthrough or a limited individual task covering the affected learning objectives. This is an exception to the general rule on make-up work.

Difficulty explaining your work may affect your individual mark under the grading criteria above. On its own, it does not establish academic misconduct.

## Accessibility Needs

The University of Toronto is committed to accessibility. If you require accommodations for a disability, or have any accessibility concerns about the course, the classroom or course materials, please contact Accessibility Services as soon as possible: <https://www.utsc.utoronto.ca/ability/welcome-accessability-services>
