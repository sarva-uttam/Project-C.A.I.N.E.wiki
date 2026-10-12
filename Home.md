# PROJECT C.A.I.N.E. Wiki

> **A boy. A stranger on a screen. An archive that knows too much.**

Welcome to the public Wiki for **PROJECT C.A.I.N.E.**, a browser-based psychological mystery created and developed by **Uttam Torry**.

This Wiki introduces the game, explains how to play and provides a spoiler-free look at the software behind it. It is intended for players, curious visitors and developers interested in the project.

**The mystery is yours to uncover.** This guide does not reveal puzzle solutions, terminal identities or story endings.

## Contents

- [About the game](#about-the-game)
- [Availability and development](#availability-and-development)
- [Your first connection](#your-first-connection)
- [Terminal controls](#terminal-controls)
- [Talking to John](#talking-to-john)
- [Discoveries and the archive](#discoveries-and-the-archive)
- [Saves and progress](#saves-and-progress)
- [Display, sound and accessibility](#display-sound-and-accessibility)
- [The software behind the screen](#the-software-behind-the-screen)
- [Feedback and community](#feedback-and-community)
- [Frequently asked questions](#frequently-asked-questions)
- [Creator and licensing](#creator-and-licensing)

## About the game

Caine is at his computer when a stranger named John begins speaking through the screen.

John teaches him how to navigate an archive. What initially looks like a collection of ordinary files soon becomes something more personal: family photographs, handwritten notes, documents and songs that invite questions.

Players explore the fictional filesystem, examine discoveries and talk to John. Progress depends on observation, reading and recognising connections between details.

### A computer as a storytelling space

The terminal is part of the experience. A folder name, a line of text, an old photograph or a pause in the conversation can carry meaning.

PROJECT C.A.I.N.E. combines:

- **Interactive fiction:** a story experienced through text and conversation.
- **Terminal exploration:** navigation through a simulated computer filesystem.
- **Environmental storytelling:** discoveries that communicate through objects and records.
- **Mystery puzzles:** details that reward attention and interpretation.
- **Psychological atmosphere:** familiar surroundings made increasingly uncertain.

### The visual direction

The game draws on the appearance of 1990s computer screens: green phosphor lettering, scanlines, curved CRT glass and restrained interfaces.

Mechanical keystrokes, ambient sound and signal disturbances reinforce the feeling of communicating through an old machine.

The intended experience is intimate and uneasy—a mystery unfolding on a screen close enough to touch.

## Availability and development

**PROJECT C.A.I.N.E. is actively in development.**

Level 1, **First Contact**, is implemented in the development build. The wider campaign is still being developed. Future entries in the level selector should not be interpreted as completed, playable levels.

### Public browser access

The public play link will be announced in the [repository README](https://github.com/sarva-uttam/Project-C.A.I.N.E#readme) once the hosted build is verified.

The intended delivery is a browser game, with the development source maintained in a separate private repository.

### Official domain

**An official domain is coming soon.**

The address will be shared when it is ready. No release date is currently announced.

### What this repository contains

This public repository is the project’s showcase and community hub. It contains public information, screenshots and supporting documentation.

Cloning this repository does not install the game or provide access to its private development source.

## Your first connection

When browser access is available:

1. Open the official play link.
2. Review the display, audio and accessibility settings.
3. Choose **New Game**.
4. Follow the opening conversation.
5. Let John introduce the terminal.
6. Explore at your own pace, keeping the current situation in mind.

You do not need command-line experience. The opening introduces the commands used in the game.

A desktop or laptop with a keyboard is recommended for the terminal experience. The interface also includes pointer-based controls and an optional icon view.

### A few spoiler-free habits

- Read the introductory files inside folders.
- Pay attention to warnings.
- Look closely at photographs and documents.
- Ask questions when something is unclear.
- Revisit discoveries when a new detail changes your understanding.
- Use the pause menu when you need a break.

The game includes time pressure and consequences within its fiction. Pausing is different from leaving an attempt running.

## Terminal controls

The command centre is where you navigate and inspect the archive.

| Command | Purpose | Example |
|---|---|---|
| `dir` | List the current folder’s contents | `dir` |
| `cd FOLDER` | Enter a folder | `cd ARCHIVE` |
| `cd ..` | Return to the parent folder | `cd ..` |
| `type FILE.TXT` | Read a document | `type README.TXT` |
| `help` | Display command help | `help` |

These examples introduce navigation without revealing puzzle answers.

### Commands and conversation

The command centre and John’s conversation panel serve different purposes.

- Use the **command centre** to navigate folders and open files.
- Use **John’s panel** to ask questions and respond to the conversation.

If a sentence is treated as an invalid command, check which panel has focus.

### Keyboard editing

The interface supports familiar text-entry controls, including cursor movement, Backspace and Delete. The command centre also provides command-history navigation.

The in-game **Controls** page is the reference for the current build.

### Your device is not the archive

The terminal is simulated.

Its commands operate on the game’s fictional filesystem. They do not execute shell commands or browse files on your computer.

## Talking to John

John is your guide through the connection.

You can type questions into his conversation panel or select prepared questions when they appear. These prompts provide a way into the conversation without requiring you to guess the exact wording.

His responses are authored for the game and selected according to the question and current situation.

Not every question receives a complete explanation. Sometimes the way an answer is delivered matters as much as its wording.

### What to expect

- Guidance while learning the interface.
- Reactions to discoveries and events.
- Responses to questions about the situation.
- Carefully limited answers where the mystery requires them.

This Wiki does not explain John’s identity, motives or protected story information.

## Discoveries and the archive

Exploration can uncover several kinds of material:

| Discovery | How you experience it |
|---|---|
| Photographs and images | Open them in the image viewer |
| Documents and notes | Read their contents |
| Songs and recordings | Use the available playback controls |

Some discoveries feel familiar. Others seem out of place. Their significance may become clearer later.

### The image viewer

Images can be examined more closely using the viewer’s zoom and movement controls. Follow the instructions displayed beneath the image to navigate or close it.

### The discovery archive

The **Archive** on the main menu is your collection of found material.

It organises discoveries by level and separates them into:

- **Songs**
- **Images**
- **Texts**

List and grid presentation options let you choose how to browse the collection.

The discovery archive is separate from campaign progress. Its purpose is to let you return to material you have encountered, rather than expose every file in the game.

## Saves and progress

The browser version stores information locally on your device.

### What is stored

The current implementation maintains separate records for:

- Campaign progress and level records.
- Player knowledge carried between attempts.
- Display and audio preferences.
- Archive discoveries.
- Opening-viewing progress used by the skip feature.

### Continuing a game

A saved campaign preserves progress and accumulated knowledge. Continuing is not an exact restoration of every moment on screen: the current save model resumes through the next attempt’s starting point.

An unfinished attempt’s location, timer and temporary state should not be confused with persistent progress.

### Browser and device limitations

Local saves belong to the browser profile and website address where they were created.

They do not automatically transfer to:

- Another browser.
- Another device.
- Another browser profile.
- A different website origin or official domain.

Clearing the website’s stored data can remove saves, settings and discoveries. Private browsing may also limit how long data remains available.

### New Game

Starting a new campaign resets story progress after confirmation. Settings and the discovery archive are maintained separately.

Clearing browser storage is a broader action and can remove all of these records.

## Display, sound and accessibility

Settings allow you to adjust the presentation while retaining the game’s rules and consequences.

### Display

Available options include:

- Text size.
- Terminal colour palettes.
- Optional amber command highlighting.
- Screen curvature.
- Terminal or icon-based folder views.
- List or grid presentation for archive categories.

### Audio

Audio settings include sound controls and separate volume options for ambience and effects.

Sound contributes to the atmosphere, but you can adjust it before beginning.

### Motion and danger effects

The game includes flashing, glitches and sudden audiovisual effects.

Options include:

- Reduced motion.
- Reduced danger effects.
- Disabled danger effects.
- Narrative typing-speed adjustments.

Reduced or disabled visual effects change how events are presented. They do not remove the underlying gameplay consequences.

### Content notice

The game includes psychological tension and references to death and violence.

It is not a formally age-rated release. Consider the themes and effects before playing, and adjust presentation settings to suit your needs.

Accessibility remains part of ongoing testing and refinement. Feedback about readability, navigation or assistive-technology use is welcome.

## The software behind the screen

PROJECT C.A.I.N.E. uses a custom **TypeScript** engine with **HTML, CSS and browser APIs**.

The game runtime and static build have no third-party package dependencies. Separate development tools may have their own requirements.

### Architecture

The project separates three main responsibilities:

| Area | Responsibility |
|---|---|
| Game engine | Commands, dialogue, session state and gameplay events |
| Authored content | Level structure, files, story text and dialogue |
| Browser presentation | Interface, image viewing, sound and CRT effects |

This separation supports continued development while keeping story content and presentation distinct from the underlying rules.

### Virtual filesystem

A command parser interprets the player’s input and resolves paths within the game world.

Folders and files are game data. The interface can display them as terminal listings or icons without changing what they represent.

### Dialogue system

The engine matches questions against authored dialogue and checks whether a response fits the current context.

Response selection also handles repetition, allowing conversations to vary without requiring a live generative service during play.

### State and persistence

The software distinguishes the current connection from information retained between attempts.

Local save records are validated before use. Settings and discoveries are stored separately from campaign progress.

### Browser presentation

The interface combines:

- DOM-based text and controls.
- CSS styling and visual effects.
- Browser audio.
- Image viewing.
- Local storage.
- CRT-inspired rendering.

### Quality checks

The development repository includes automated engine tests and browser checks for gameplay and menus.

These checks support development, but playtesting remains necessary. Story pacing, clarity and atmosphere cannot be assessed by automated tests alone.

### Delivery

The game produces a static browser build. A GitHub Actions workflow supports building and publishing that output to GitHub Pages.

The public showcase can link to the hosted game while the source repository remains private.

## Feedback and community

Use [Discussions](https://github.com/sarva-uttam/Project-C.A.I.N.E/discussions) for:

- First impressions.
- General questions.
- Suggestions.
- Story theories.
- Conversations with other players.

Use [Issues](https://github.com/sarva-uttam/Project-C.A.I.N.E/issues) for reproducible technical problems.

### Reporting a bug

Please include:

1. Your device and operating system.
2. Your browser and version.
3. What you were doing.
4. The steps needed to reproduce the problem.
5. What you expected.
6. What happened instead.
7. A screenshot, if useful.

Do not publish personal information, credentials or raw browser-storage dumps.

### Spoiler etiquette

Keep solutions and revelations out of titles.

Use a clear warning before discussing discoveries that could change another player’s understanding of the story. Hidden details can be presented with Markdown:

```html
<details>
<summary>Spoiler: discussion of a discovery</summary>

Write the spoiler here.

</details>
```

### Community expectations

Be respectful, welcome new players and make room for different interpretations.

Criticism is useful when it explains the problem. Describe what felt unclear and what might improve it.

## Frequently asked questions

### Is this a downloadable desktop game?

The current implementation is a browser game. Native applications are not being announced as available.

### Do I need an account?

The current game does not require a player account.

### Do I need to know CMD?

No. The opening introduces the terminal commands.

### Can the terminal access my computer?

No. It operates within the game’s virtual filesystem.

### Are all campaign levels finished?

No. Level 1, **First Contact**, is implemented in the development build. The wider campaign remains in development.

### Can I play from this repository?

This repository is a showcase. Use the verified play link when it is announced in the README.

### Will my save follow me to another device?

Not automatically. Saves are stored locally in the current browser profile and website origin.

### Can I reduce the flashing?

Yes. Settings include reduced or disabled danger effects and reduced motion.

### Is the game source open source?

The development source is private. The public showcase has its own licensing scope, described below.

### Can I support the project?

Following the repository, sharing the public page and providing thoughtful feedback all help. An optional coffee-support link will be announced if one becomes available.

## Creator and licensing

**PROJECT C.A.I.N.E.** is created and developed by **Uttam Torry**.

[Visit the developer’s GitHub profile](https://github.com/sarva-uttam)

The public showcase’s original documentation and any code explicitly published there are covered by its [MIT License](https://github.com/sarva-uttam/Project-C.A.I.N.E/blob/main/LICENSE).

That licence does not release the private game source, narrative, artwork, photographs, music, recordings, branding or gameplay screenshots under MIT. Those materials retain their applicable rights and terms.

Support is optional and is not a condition of using material covered by MIT.

## Useful links

- [Project repository](https://github.com/sarva-uttam/Project-C.A.I.N.E)
- [README and availability updates](https://github.com/sarva-uttam/Project-C.A.I.N.E#readme)
- [Gameplay screenshots](https://github.com/sarva-uttam/Project-C.A.I.N.E/tree/main/docs/screenshots)
- [Community Discussions](https://github.com/sarva-uttam/Project-C.A.I.N.E/discussions)
- [Bug reports](https://github.com/sarva-uttam/Project-C.A.I.N.E/issues)
- [MIT License](https://github.com/sarva-uttam/Project-C.A.I.N.E/blob/main/LICENSE)

---

*An old screen. A new connection.*

**Created and developed by Uttam Torry.**