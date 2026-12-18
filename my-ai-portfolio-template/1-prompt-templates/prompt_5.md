# Prompt 05: <short title>

**Task:** Role vs instruction based

## Weak prompt (before)
```
Generate release notes from the following Git commit messages.

Group the changes into features, bug fixes, and improvements.
Use bullet points and simple language.
```

## Improved prompt (after)
```ROLE:
Act as an experienced software release manager who specializes in
creating clear and professional software release notes.

TASK:
Generate release notes from the given Git commit messages.

CONTEXT:
The project is a Release Notes Generator.
The input contains commit hashes, authors, dates, commit messages,
files changed, and release tags.

INSTRUCTIONS / CONSTRAINTS:
1. Analyze each commit message carefully.
2. Categorize changes into Features, Bug Fixes, Improvements,
   and Other Changes.
3. Remove duplicate entries.
4. Do not create information that is not present in the commits.
5. Highlight important updates.
6. Use clear and simple language.
7. Maintain consistency throughout the release notes.

FORMAT / AUDIENCE / TONE:
- Use the release version as the heading.
- Organize content using clear section headings.
- Use bullet points for individual changes.
- Write for developers and end users.
- Maintain a professional, concise, and informative tone.
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before |3  |  3|  3| 3 |
| ChatGPT | after |  5| 5 |5 | 5 |
| Gemini | before | 3 | 3 | 3 | 3 |
| Gemini | after | 5 |  5|4  | 5 |
| Claude | before | 4 | 3 |  3| 4 |
| Claude | after | 5 | 5 |5  |5  |
| Copilot | before |  3| 3 |  3| 3 |
| Copilot | after | 5 | 4 | 5 | 4 |

## Failure observed
- The instruction-based prompt generated basic release notes.
- The output sometimes lacked professional wording.
- The categorization was not always consistent.
## Change made
- Added a specific role: Experienced Software Release Manager.
- Defined the expertise and responsibility of the AI.
- Included project context.
- Specified the expected structure, audience, and tone.
## Result after change
Improved
The role-based prompt produced more professional and organized release notes. 
Assigning a specific role helped guide the AI's writing style and approach.
## Honest conclusion
Instruction-based prompting tells the AI what to do, while role-based prompting tells the AI what perspective or expertise to adopt while performing the task.

For my Release Notes Generator project, role-based prompting combined with clear instructions is more effective because it produces professional, consistent, and well-organized release notes. However, assigning a role alone does not guarantee accuracy; clear instructions and reliable input data are also important.
