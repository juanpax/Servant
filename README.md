# Servant

Servant is a Windows desktop text expander for reusable snippets. Save a template under a short trigger, such as `..mytemplate`, then type that trigger in an editor. Servant removes the trigger and pastes the saved text in its place.

It is intended for text you write repeatedly: email replies, code fragments, commands, signatures, documentation blocks, and other boilerplate.

## How it works

1. Start Servant and add a **blurb** (a saved template).
2. Give it a unique **pattern**, for example `..deploy` or `..meeting-notes`.
3. Choose plain text or rich text, enter the content, and save it.
4. Leave Servant running and type the pattern in another application.
5. When the pattern is complete, Servant removes it and pastes the matching blurb into the focused window.

For example, a blurb with the pattern `..hello` and the following content:

```text
Hello,

Thank you for getting in touch.
```

expands when you type `..hello` in a text field or editor while Servant is active.

## Features

- Create, edit, and delete reusable blurbs.
- Use memorable trigger patterns; `..mytemplate` is simply a useful convention.
- Expand blurbs system-wide in the currently focused Windows application.
- Pause and resume expansion from the main window without closing the application.
- Store blurbs locally in the included SQLite database.
- Create plain-text or Rich Text Format (RTF) blurbs.
- Format RTF blurbs with font family, font size, colour, bold, italic, underline, strikeout, and alignment.
- Preserve RTF when pasting into supported Microsoft Office windows, including Word, PowerPoint, and Outlook. Other applications receive a plain-text version.
- Export selected blurbs to `Servant.txt` and import them later.
- Change the main window colour.
- Prevent more than one Servant instance from running at once.

## Import and export

Servant exports selected blurbs to a text file named `Servant.txt`. Each exported entry contains four lines:

```text
pattern
format
text
=================================================================
```

Import expects that same four-line structure. This makes it possible to move a set of templates between installations or keep a backup of your blurbs.

## Important behavior

Servant uses a global Windows keyboard hook. When it recognizes a pattern, it copies the blurb to the Windows clipboard, sends Backspace for each character of the pattern, and sends the standard paste shortcut to the foreground application.

- The clipboard is replaced whenever a blurb expands.
- Expansion happens only while Servant is running and not paused.
- Choose patterns that are unlikely to occur accidentally. Prefixing patterns with `..` is a practical way to keep them distinct.
- Rich-text preservation is limited to the Office-style window titles supported by the application; elsewhere the rich text is converted to plain text.
- Servant is Windows-only because it depends on Windows keyboard, clipboard, and window APIs.

## Requirements

- Windows
- .NET Framework 4.6.1 or later
- Visual Studio with .NET desktop development tools, if building from source
