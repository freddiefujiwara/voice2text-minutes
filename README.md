# voice2text-minutes

This is a set of steps for an AI.

You give the AI a folder with voice files.
The AI listens to the files, one by one.
It writes down what people said.
It saves the text in the same folder.

## What it does

1. It counts all the voice files in the folder.
2. It checks the language of each file. Japanese, English, and Chinese can be mixed.
3. It turns the voice into text.
4. It writes clear, easy text. It does not drop important things. It keeps decisions, tasks, names, dates, and numbers. It does not copy the talk word by word. It starts with a short summary. Then it groups the talk by topic, with short lines.
5. If it cannot hear a part, it writes "unclear". It does not guess a name.
6. It saves the text in the same folder as the voice files.
7. Only if you ask, it deletes a voice file after the text is saved. It checks the text first.
8. Only if you ask, it sends the text by email. It does not wait for all files. When one is done, it sends that one.

## How to use

Put `SKILL.md` in the place where your AI keeps its skills.

Then tell the AI which folder has the voice files.
Ask like this:

"Turn all the voice files in this folder into clear, easy text. Save the text in the same folder."

## What you need

- A tool that turns voice into text
- A way to open the folder with the voice files
- A way to send email, if you want the text by email

## License

MIT
