# I Asked AI to Review My printf, Then I Checked Its Work

## 1. Introduction

For the Holberton School printf project I wrote my own `_printf` in C. It's small: four source files, about 186 lines, supporting `%c`, `%s`, `%%`, `%d` and `%i`.

My teammate Lamar and I each wrote a _printf in C. We chose my version as the team version. Then each of us did a separate AI-assisted code review: I focused on variadic argument handling, and Lamar focused on error handling and edge cases.

For this exercise I gave the whole codebase to AI reviewers and asked for a review only. No rewriting, no fixes. Then I tried to check what they said instead of just believing it. I didn't change the code at any point.

## 2. Focus area

I picked variadic argument handling (`va_list`).

Every conversion in printf gets its data through it, and the compiler can't check what the caller actually passes. So if one read goes wrong, everything after it goes wrong too.

In my code, `_printf` hands `args` to separate handler functions by value, then keeps using the same `args` for the next specifier. That's the part I wanted to look at closely.

## 3. The prompt

First review, sent to ChatGPT, verbatim:

```text
Role
Act as a Senior C Programming Engineer and Software Code Reviewer.
Project
Perform a comprehensive code review of the following Holberton School printf project:

https://github.com/1xfadwa/holbertonschool-printf

Review the entire codebase, including all source files and header files. Do not review only individual functions in isolation. Understand how the files work together.
Review Objectives
Evaluate the code carefully in the following areas:

1. Code Structure and Readability
   * Evaluate the organization of functions and files.
   * Assess naming conventions, readability, and documentation.
   * Identify any structural or maintainability concerns.
2. Logical Correctness
   * Check whether the implementation behaves correctly.
   * Evaluate format specifier handling and function pointer usage.
   * Identify logical errors or inconsistent behavior.
3. Memory Safety and Low-Level Concerns
   * Review variadic argument handling (`va_list`, `va_start`, `va_end`, `va_arg`).
   * Examine pointer usage and type safety.
   * Check for memory-related risks and low-level C programming concerns.
4. Edge Cases and Undefined Behavior
   * Examine NULL inputs, empty strings, negative numbers, and integer limits.
   * Check unsupported or incomplete format specifiers.
   * Identify possible undefined behavior and unexpected outputs.
5. Efficiency and Architectural Decisions
   * Evaluate algorithmic efficiency and function responsibilities.
   * Assess the dispatch mechanism and overall design.
   * Identify architectural limitations and potential scalability concerns.

Important Restrictions
This is a CODE REVIEW ONLY task.

* DO NOT rewrite any code.
* DO NOT optimize the implementation.
* DO NOT fix issues automatically.
* DO NOT generate replacement functions or files.
* DO NOT modify the repository.
* DO NOT suggest rewritten code as a solution.

Your responsibility is to analyze, identify, explain, and report findings only.
Expected Review Format
Structure your review as follows:

1. Project Overview: Briefly describe the implementation and its architecture.
2. Strengths: Identify what is implemented correctly and what is well-designed.
3. Detailed Findings: Organize findings according to the five review objectives.
4. Issues and Risks: For each issue, include:
   * Severity (Critical, High, Medium, or Low).
   * Affected file and line number, if available.
   * Explanation of the problem.
   * Why it matters.
   * A scenario in which the issue could occur.
5. Edge Case Assessment: Summarize how the implementation handles important edge cases.
6. Overall Assessment: Provide a balanced evaluation of code quality, correctness, safety, and maintainability.

Be precise and objective. Do not invent issues. Distinguish between confirmed bugs, potential risks, and design limitations. If something cannot be verified, explicitly state that.

Provide a complete professional code review without changing or generating any source code.
```

For a second opinion I used a Claude agent. I pasted the code into the prompt and told it not to run anything. Verbatim:

```text
You are a code reviewer for a C implementation of `printf`. The complete codebase is below. It was written for a Holberton School project and is compiled with `gcc -Wall -Werror -Wextra -pedantic -std=gnu89`.

Review it and give feedback on:
1. Code structure and readability
2. Logical correctness
3. Memory safety and low-level concerns
4. Edge cases and undefined behavior
5. Efficiency and architectural decisions

Do not rewrite, optimize or fix the code. Give review feedback only. For each finding, name the file and function, explain your reasoning, and state how severe it is.

Answer from the code below alone, without running any tools.

[full contents of README.md, main.h, _printf.c, _putchar.c and handlers.c]
```

## 4. Summary of the AI feedback

Both reviews raised these problems:

- Passing `va_list` by value and then reusing it. They did not describe it the same way, though. The Claude review called it undefined behavior and rated it Critical. The ChatGPT review said the caller's `va_list` becomes "indeterminate" and called it a "portability and language-semantics concern" rated High, but it never used the words "undefined behavior" for it.
- Errors from `write` aren't handled properly, so the returned count can be wrong.
- Output is one system call per character.
- A trailing `%` returns -1 after some output was already printed.

Both also said that the `INT_MIN` handling, the `NULL` string handling and the `NULL` format check are correct. Only the ChatGPT review commented that the code uses no dynamic memory.

The ChatGPT review numbered 19 findings, but 6 of them were positive notes or correct behavior, and several of the others were generic: a thin README, no tests, a linear table search. The Claude review listed 9 findings, all of them issues. It was shorter, and it was the only one that flagged the `%ld` argument problem I describe below.

## 5. Critical evaluation

I wanted to test the claims, so I ran them. Everything below is from the unmodified code, built with the project flags.

- On x86-64, `_printf("%d %d %d", 1, 2, 3)` printed `1 2 3`.
- Built as 32-bit, the same call printed `1 1 1`.
- On 32-bit, `"%d %d %s"` with `1, 2, "x"` crashed with a segmentation fault.
- AddressSanitizer and UBSan on x86-64 reported nothing.

I reproduced these results on my own machine (Ubuntu 22.04, gcc 11).

What this showed me: the C standard (C11 §7.16) says that once another function calls `va_arg` on a `va_list`, the caller's copy is indeterminate. So any format with two or more argument conversions is undefined behavior everywhere. On x86-64 it works because of how `va_list` is defined there, not because the code is right.

That's where I disagree with the ChatGPT review. It described the same rule correctly, but it stopped short of calling it undefined behavior and rated it a High portability concern. In another section it also praised the variadic handling as correct. Those two don't fit together. The `va_arg` types are right, but the way the `va_list` is shared isn't. I think Critical is the fair rating, which is what the Claude review gave it.

Other things I found wrong or weak in it:

- The line numbers don't exist. It cites `_printf.c` lines like 388 to 431, but the file has 70 lines. My prompt asked for line numbers "if available", so I think it filled them in anyway.
- For a closed stdout it said the count might be positive. In my test it was -6, because each failed `_putchar` adds -1. A positive wrong count is still possible if a write fails partway through, or from `print_string`, which ignores the result of `_putchar`. So its finding is right in substance, and only the scenario was imprecise.
- One finding said the divisor loop is fine and still rated it Low. That's not really a finding.

There was also a bug the ChatGPT review missed. `%ld` isn't supported and consumes no argument, so a following `%s` reads the `long` as a pointer. With `"%ld %s"`, `5L`, `"x"` I got a segmentation fault on both x86-64 and 32-bit. Only the Claude review flagged it.

What I couldn't check: I didn't test AArch64, so I can't confirm the Claude review's claim about it. I also can't say how common the 32-bit failure would be, since most machines people test on are x86-64.

## 6. Reflection on AI as a reviewer

**Strengths.** It was fast and good at things you can see by reading: the `INT_MIN` handling, `NULL` checks, `char` being promoted to `int`, unchecked return values. It spotted the main `va_list` problem without running anything.

**Limitations.** It couldn't prove the bug, and the first review hedged on it. It padded the list with generic points. It also sounded equally sure when it was right and when it was wrong, like the line numbers.

**Risks in low-level C.** The scary bugs here are the ones that work on your own machine. My build had no warnings and the sanitizers stayed quiet. A hedged warning like "depends on the platform" can make you skip a real bug, and a confident "looks fine" can too.

## 7. Conclusion

From what I saw, an AI review is useful as a first pass. It points at suspicious places, especially undefined behavior it can name from the standard.

I wouldn't treat it as a verdict on systems code. Test its claims on more than one platform, and decide the severity yourself. It helped most when I treated it like a colleague who might be wrong and checked its work.
