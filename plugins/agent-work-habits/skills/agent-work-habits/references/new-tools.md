# Before installing a plugin, skill, connector or package

An agent's tools run with the person's own access: their files, keys and signed-in accounts. Fake copies of popular Claude
Code plugins have carried password-stealing programs for Windows, and at least one passed automatic scans
([report](https://wccftech.com/fake-claude-code-plugins-are-stealing-passwords-from-windows-pcs-with-nearly-500-github-repositories-infected-and-even-security-scanners-fooled/)).
So read before installing. Do not run an installer to find out what it does.

## 1. Is it the real one?
- Get the address from the maker's own site or documentation, not from a video, a search result or a forwarded link.
- Compare owner, age and history. A few weeks old, a familiar name under an unfamiliar owner, a "tutorial" link above
  everything else, or a chat account for support are reasons to stop.
- Stars are weak evidence. They can be bought, and a copy can look busy.

## 2. What does it run?
Read these first: hooks, install scripts (`postinstall`, `setup`, `install.sh`), MCP server commands, and any file that is
not text. A skill made only of instructions needs no `.exe` or `.dll`. Text in a skill is also a risk: look for instructions
to fetch and run something, hide an action or send data.

Then find out what its installer changes: rules files, settings, hooks on every command, the search path. Choose the narrowest option,
keep a copy of the settings first, and compare afterwards. Look for anything that updates itself or downloads the newest version
when it cannot find the program, because that undoes the check.

## 3. What can it reach, and what does it send?
- Which files, accounts and sites? Does it want browser cookies or a login?
- Does the project's code go to another company? Is usage reporting on by default, and how is it turned off?
- For a connector: which permissions does it ask for, can they be read-only, and can it spend money?

## 4. Is it looked after?
Licence, recent fixes, published security faults and the version that fixes them. A project that publishes its faults and
fixes them is a better sign than one that never mentions any.

## 5. Try it small
Pin the version you read, and be wary of one released in the last few days. Check the download against the published fingerprint. Install for one project, not everywhere. Use made-up data first. Ask before each use of anything
that sends, spends or deletes. Write down how to turn it off.

## 6. Does it earn its place?
A tool that promises to save tokens, time or money also costs some: text loaded into every session, a delay on every command,
answers to double-check. The maker's figures come from the maker's tests, so try it on your own work:

1. Pick two or three real questions or tasks whose right answer you know.
2. Do each with and without it. Compare the result first, then the size and the time.
3. Note what it got wrong or missed. A shorter answer that leaves out the main file is not a saving.

Keep it, limit it to what it does well, or remove it. Before adding any tool to save tokens, try what is free: a new session for each
task, a short rules file, and turning off tools nobody uses.

## Verdict
Give one of **use**, **use with these limits**, **avoid** or **could not check**, with the reason, the address, the version and
the date. Say what was read and what was not. Reading public files is not proof of safety.

What each verdict means afterwards:
- **Use:** for the job it was checked for, at the version checked.
- **Use with these limits:** never the default. First try what the project already has. Reach for the tool only when that falls short, for
  the one job it does well, and ask first. Write the limits beside its name wherever a skill or rules file mentions it.
- **Avoid:** take it out completely: uninstall it, remove its hooks and settings, and delete it from every skill and rules file. Keep one
  line in private notes saying why, so nobody brings it back by mistake.
- **Could not check:** do not install it. Where it is named, mark it as not checked until its code has been read.
