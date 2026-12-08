# Library Services
- Tr Char Change: Workflow to change Turkish characters in files
  Character Replacements:
  ```
  space space > space
  ğĞ > g
  İı > i
  ý > i
  şŞ > s
  öÖ > o
  üÜ > u
  çÇ > c
  _ > -
  & > deletes it
  : > deletes it
  / > deletes it
  space > -
  . > -
  % > deletes it
  ( > -
  ) > -
  -- > -
  -. > -
  @.* > -
  … > -
  , > deletes it
  jpeg > jpg
  ```
- Open in iTerm2: Workflow to open selected files and folders in iTerm2 from Finder
- Open in VSCode: Workflow to open selected files and folders in VSCode from Finder
- Claude - ask: Workflow to start a new Claude chat with the selected text as the prompt (up to 16 KB)
- Claude - codeHere: Workflow to start a new Claude Code session in the selected folder
- Copy Path: Workflow to copy the full paths of the selected files and folders to the clipboard (one per line)
- Claude - send: Workflow to start a new Claude Cowork task with the selected files and folders attached (up to 32)

## Installation
```bash
git clone git@github.com:tarikkavaz/Services.git ~/Library/Services
```

Add to ~/Library/Services folder and you'll see these workflows when selecting files.
