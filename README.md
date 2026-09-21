# STL+ Dialogue

A Yarn Spinner 3 dialogue project for STL+.

Planning metadata stays in the [stl+ all dialogue Google Doc](https://docs.google.com/document/d/1nYQLvUvIuFf3pU5WWNzt0KS-TnQmZeUWSrldrJ8aHOg/edit?usp=sharing). This repository contains only the Yarn project and dialogue scripts.

Read [CONTEXT.md](CONTEXT.md) before implementing dialogue. It defines the project conventions for player stats, profile callbacks, relationship state, memories, naming, branching, and choice design. A non-compiled reference scene is available at [`examples/dialogue-template.yarn`](examples/dialogue-template.yarn).

## Getting started

1. Open this repository as a folder in Visual Studio Code.
2. Install the recommended **Yarn Spinner** extension when prompted.
3. Open `stl-dialogue.yarnproject`. The extension will discover every `.yarn` file under `dialogue/`.
4. Choose a node in the Yarn Spinner sidebar or graph view to begin writing and previewing it.

## Layout

```text
dialogue/
  allen/
    chat-1.yarn
    date-1.yarn
    ...
  thea/
  ...
  shared/
    calendar-events/
    endings-for-nobody-in-particular/
    ...
stl-dialogue.yarnproject
```

Each of the 12 character directories contains one file for every conversation listed in the Google Doc:

- chats 1–3
- dates 1–3
- Facejam calls 1–2
- hangouts
- relationship check-in
- not yet
- good, secret, and bad endings

Each scaffold contains a unique Yarn node title and a safe placeholder:

```yarn
title: Allen_Date1
---
// TODO: Replace this placeholder with dialogue.
<<stop>>
===
```

Replace the placeholder between `---` and `===` with standard Yarn dialogue:

```yarn
title: Allen_Chat1
---
Allen: Hey. Have you seen anything good lately?
-> Not recently.
    Allen: We should fix that.
-> I watched that blue alien movie you mentioned.
    Allen: Finally, someone with taste.
===
```

Node titles use `<Character>_<Conversation>` and are unique across the project. Schedules and planning status remain in the Google Doc; implementation conventions and the shared dialogue-state model live in `CONTEXT.md`.

## References

- [Yarn Spinner project files](https://docs.yarnspinner.dev/write-yarn-scripts/yarn-spinner-editor/yarn-spinner-project-files)
- [Nodes and lines](https://docs.yarnspinner.dev/write-yarn-scripts/scripting-fundamentals/lines-nodes-and-options)
- [Official VS Code extension](https://marketplace.visualstudio.com/items?itemName=SecretLab.yarn-spinner)
