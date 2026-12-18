# Prompt 04: <short title>

**Task:** zero shot vs few shot

## Weak prompt (before)
```
Generate release notes from the following Git commit messages.

Make them clear and professional.
```

## Improved prompt (after)
```ROLE:
Act as an experienced software release manager.

TASK:
Generate professional release notes from the Git commit messages provided.

CONTEXT:
The project is a Release Notes Generator.
The input contains commit hashes, authors, dates, commit messages,
files changed, and release tags.

INSTRUCTIONS / CONSTRAINTS:
1. Group commits into Features, Bug Fixes, Improvements, and Other Changes.
2. Use simple and professional language.
3. Remove duplicate information.
4. Do not invent features or changes.
5. Highlight important updates.
6. Follow the examples below.

EXAMPLE 1:
Input:
"Added user login functionality"
"Fixed password reset error"

Expected Output:
Features:
- Added user login functionality.

Bug Fixes:
- Fixed an error in the password reset process.

EXAMPLE 2:
Input:
"Improved dashboard loading speed"
"Updated application documentation"

Expected Output:
Improvements:
- Improved dashboard loading performance.

Other Changes:
- Updated application documentation.

FORMAT / AUDIENCE / TONE:
- Use headings and bullet points.
- Write for software developers and end users.
- Maintain a professional, concise, and easy-to-understand tone.
- Include the release version at the beginning.
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before | 3 | 2|  3|  5|
| ChatGPT | after | 5 | 5 | 5 | 5 |
| Gemini | before |  3|  3| 3 | 3 |
| Gemini | after | 5 | 5 |5  |5  |
| Claude | before |  4|  3|  3|  4|
| Claude | after | 5 |  5|  5| 5 |
| Copilot | before | 4 |5  | 5 |4  |
| Copilot | after | 5 | 5 |  5|  5|

## Failure observed
- The zero-shot prompt sometimes produced incomplete release notes.
- Commit messages were not always grouped correctly.
- The output format was inconsistent.
## Change made
- Added a clear role and task.
- Provided project background and context.
- Added two input-output examples.
## Result after change
Improved
The few-shot prompt produced more structured, relevant, and consistent release notes. Providing examples helped the AI understand the expected output.

## Honest conclusion
Zero-shot prompting is useful for simple tasks because it requires only instructions without examples. Few-shot prompting provides examples that guide the AI toward the expected response.

For my Release Notes Generator project, few-shot prompting is more effective because it helps maintain consistent formatting, accurate categorization, and professional release notes. However, the quality still depends on the clarity and accuracy of the input data.
