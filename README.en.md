[Lee esta página en español](README.md)

# Template for your UTEM thesis defense

It helps you prepare the slides, what you will say and the rehearsals of your defense.

![Three steps: you give your thesis, the AI writes a draft and you review it and rehearse.](docs/images/from-thesis-to-defense.en.svg)

## The idea in one minute

You finished your thesis and in a few weeks you present it to a committee. You have to sum up many pages in a few minutes, in the style of the university.

With this template:

1. **📄 Give** your thesis to Claude Code.
2. **✍️ Get** a first draft of the slides, the script and the rehearsal plan.
3. **🔍 Review** the text and fill what is missing. Data that is not there stays between brackets.
4. **⏱️ Rehearse** with a clock.

## Words you will find

| Word | What it means |
| --- | --- |
| UTEM | Universidad Tecnológica Metropolitana, a university in Chile. |
| Claude Code | An artificial intelligence assistant that reads and writes files on your computer. |
| Script | What you will say on each slide. |
| Slide pattern | A slide with the design done, where your text goes. |
| Terminal | The window where you give the computer written orders. |

## Quick start

You need a GitHub account, [Git](https://git-scm.com/downloads) and [Python](https://www.python.org/downloads/) 3.11. For the automatic draft, also [Claude Code](https://claude.com/claude-code).

1. Press **Use this template** on GitHub to create your copy. Keep it private while your thesis is not public.
2. Download your copy, open a terminal in its folder and install what is needed:

```bash
pip install -r requirements.txt
```

3. Create the `thesis` folder and save the PDF of your thesis there. That folder is not uploaded to GitHub.
4. Open Claude Code in the folder and type `/build-defense`.
5. Review the text and build the presentation:

```bash
python scripts/build_deck.py
```

With the sample content you see something like this, plus warnings about what is missing:

```text
Wrote ...build\defensa.pptx (18 slides) and ...build\guion.md. Visible slides: 665 s.
```

Without Claude Code you can edit `content/01-defensa.yml` by hand.

## One step further: what happens inside

![A file holds the text of each slide, a program copies it into the patterns and creates the deck with its script.](docs/images/how-it-works.en.svg)

The text of each slide lives in a file. A program copies one of the 17 patterns, fills it with that text and saves the script in the notes. It also warns you if you go over the time.

## Go deeper

| If you want to | Read |
| --- | --- |
| Prepare the defense step by step | [Guide (in Spanish)](content/00-guia.md) |
| Understand the program | [How it works](docs/how-it-works.md) |
| See every step and folder | [Reference](docs/reference.md) |

## Contributing

Open a task in the Issues tab. The rules are in [AGENTS.md](AGENTS.md) and the commands to check the repository are in the [reference](docs/reference.md#standard).

## License

[CC-BY-4.0](LICENSE), which allows using and adapting the content if you give credit. The logos and the identity manual in `templates/` belong to UTEM and are not covered by this license.
