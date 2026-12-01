# Stream Channeler FAQ

The questions shown on https://streamchanneler.com/faq. The site pulls this
repository when an admin presses Update on the FAQ page.

## Adding a question

Each question is a folder in `questions/`. The folder name is only used to tell
the questions apart. The questions are listed alphabetically by the question
itself.

The folder holds `question.md`. Its first line is the question as a heading, and
the rest is the answer in Markdown:

```markdown
# Why does this happen?

The answer.
```

Images go in the same folder and are linked by their file name, such as
`![A description](picture.png)`. The site serves them as image files.
