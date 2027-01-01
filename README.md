<p align="center">
  <img src="assets/scribe.svg" alt="Scribe's icon, a white pen nib on blue" width="88">
</p>

<h1 align="center">Scribe</h1>

<p align="center"><strong>Your words, at their best. Still your words.</strong></p>

<p align="center">
  A calm place to write novels, papers and everything in between.<br>
  Scribe reads along, shows you what a good editor would circle, and leaves every decision to you.
</p>

<p align="center">
  <a href="https://github.com/pylvir-labs/scribe-releases/releases/latest"><img src="https://img.shields.io/badge/Download_Scribe-2f6feb?style=for-the-badge" alt="Download Scribe, free"></a>
</p>

<p align="center">
  Windows · macOS · Linux &nbsp;|&nbsp; Free · No account · No subscription · Works offline
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/write-dark.png">
    <img src="assets/write-light.png" alt="A chapter of a novel open in Scribe: the book's chapters on the left, the text in the middle, and on the right what Scribe noticed in it">
  </picture>
</p>

## You can't see your own sentences any more. Scribe can.

Third draft, chapter twelve. You have read it so often that your eye slides straight over the
sentence that runs out of breath, the word you lean on in every scene, the line you already wrote
nine chapters ago.

Scribe notices, and tells you why it matters. It says nothing until you pause, so it never
interrupts a thought.

## An editor who never takes the pen

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/fix-dark.png">
    <img src="assets/fix-light.png" alt="A suggested edit in Scribe: 'very slowly' struck out in the text with one word offered in its place, and the buttons Apply and Cancel" width="640">
  </picture>
</p>

Every suggestion is shown in your text before anything changes. Take it, or leave it. Changed your
mind? One Ctrl+Z and it never happened. And when you broke the rule on purpose, tell Scribe once
and it lets it go.

It also knows what you are writing. Tell it you are working on a novel and it gives your sentences
room to wander. Tell it you are writing a report or an email and it reads with a stricter eye.

## Your whole book, in one place

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/library-dark.png">
    <img src="assets/library-light.png" alt="The Library in Scribe: books standing on two shelves, In progress and Finished, each with its own cover">
  </picture>
</p>

Your books stand on your own shelves. Open one and its chapters are there: drag them into a new
order, group them into parts, set a goal for the day and watch it fill.

Because Scribe has the whole book in view, it catches what you can't hold in your head: a sentence
that echoes one from an earlier chapter, or a favourite word, which you can follow through every
place you used it.

## See it as a real book

<p align="center">
  <img src="assets/book-light.png" alt="A chapter in Scribe beside its typeset page, set as it will be printed">
</p>

Your pages are typeset beside you as you write, and the finished book is one click away: title
page, contents, chapter openings and page numbers included. All 135 chapters of *Moby Dick* become
a PDF in about half a second.[^1]

## Papers that come out right

<p align="center">
  <img src="assets/paper-light.png" alt="A report in Scribe beside its preview, with a table and numbered equations">
</p>

Equations, figures, tables, citations and cross-references, numbered for you and kept in order
when you move things around. Write the argument and let Scribe handle the layout.

## What you write stays yours

Scribe works on your computer, offline. There is no Scribe account and no Scribe server.
Your draft is an ordinary file in a folder you chose: if you stop using Scribe tomorrow, every word
is still there, and any text editor opens it.

**And AI? Only if you want it.** Connect a model that runs on your own machine and Scribe can rework
a clumsy sentence, change the tone of a passage or offer the word on the tip of your tongue, like
the one in the picture above. It is there to improve what you wrote, not to write it for you.
Without it, Scribe still shows you everything it notices, corrects your spelling and makes the
simpler fixes.

## Get Scribe

<p align="center">
  <a href="https://github.com/pylvir-labs/scribe-releases/releases/latest"><strong>Download the latest version</strong></a>
</p>

| Your computer | The file to take |
|---|---|
| **Windows** 10 or 11 | `Scribe_…_x64-setup.exe` |
| **Mac** with Apple Silicon (M1 or later) | `Scribe_…_aarch64.dmg` |
| **Mac** with Intel | `Scribe_…_x64.dmg` |
| **Linux**: Debian, Ubuntu | `Scribe_…_amd64.deb` |
| **Linux**: Fedora, openSUSE | `Scribe-…-1.x86_64.rpm` |
| **Linux**: any other | `Scribe_…_amd64.AppImage` |

**Your computer will ask if you are sure the first time.** Scribe is made by a very small studio and
its installers are not signed yet, so this is expected:

- **Windows:** choose *More info*, then *Run anyway*.
- **Mac:** open Scribe once, then go to *System Settings ▸ Privacy & Security* and choose *Open
  Anyway*. On older versions of macOS, right-click Scribe and choose *Open*.
- **Linux:** the AppImage needs permission to run: `chmod +x Scribe_*.AppImage`.

## Good to know

- **Scribe's checks are for English.** You can write in any language, but only English is checked.
- **Windows is its home.** The author writes with it there, and every release is tried on it. The
  Linux version has had little testing, and the Mac version has never been run on a Mac. If you
  try either, [tell us how it went](https://github.com/pylvir-labs/scribe-releases/issues/new):
  you would be a great help.
- **AI is a separate, free install.** It runs through [Ollama](https://ollama.com), and a recent
  computer helps.

<details>
<summary><strong>More answers</strong>: updates, privacy in detail, the other files</summary>

<br>

**How do I update?** Download the new version and install it over the old one. Your writing is not
touched. *Settings ▸ Updates* can tell you when a new version is out; it never installs anything by
itself.

**What exactly can leave my computer?** Your text, only if you ask for it:

- **Spelling and grammar** are checked on your computer by [Harper](https://writewithharper.com). If
  you give Scribe the address of a [LanguageTool](https://languagetool.org) server, your text goes to
  that server too when you run the check.
- **AI** uses the model on your computer. You can choose to connect a cloud model with your own key;
  what you ask it to rewrite is then sent to it.

Three other things use the internet and send none of your writing: the thesaurus downloads its word
list the first time you look a word up; the update check, off until you turn it on, asks GitHub for
the latest version; and the preview fetches a picture if your text links to one on the web.

**The Mac says it can't open Scribe.** In a terminal:
`xattr -dr com.apple.quarantine /Applications/Scribe.app`

**What are the other files?** The `.msi` is the same Windows app, for companies that deploy with
Windows Installer. The `.app.tar.gz` files are the Mac app without its disk image. Windows also needs
WebView2, which comes with Edge.

**Is the source code here?** No. This repository holds the installers and the
[notes of each release](https://github.com/pylvir-labs/scribe-releases/releases).

</details>

---

<p align="center">
  <strong>Open a blank page. Scribe will be reading.</strong><br>
  <a href="https://github.com/pylvir-labs/scribe-releases/releases/latest">Download Scribe</a>
  ·
  <a href="https://github.com/pylvir-labs/scribe-releases/releases">What's new</a>
  ·
  <a href="https://github.com/pylvir-labs/scribe-releases/issues/new">Tell us what you think</a>
</p>

[^1]: 208,458 words, timed at 454 ms on an Intel i7-14700K in December 2026. A laptop will take longer.
