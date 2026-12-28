# Blood projects

Public projects written in [Blood](https://github.com/anomalyco/blood), Anomaly's programming language, by the
tool each one replaces. Unofficial, and not affiliated with Anomaly.

This is the public data behind [Built with Blood](https://builtwithblood.com/), where you can search the list by tool.

**[Add a project, correct an entry or remove yours](https://github.com/Vhailors/blood-projects/issues/new/choose)**.
[CONTRIBUTING.md](CONTRIBUTING.md) has the rules.

- `projects.json` is the list. A program writes it once a day from public GitHub, so a change made to it by hand
  is gone a day later.
- `corrections.json` holds the changes people suggested and we took over. The program applies them on every run.

Listed is not checked: nobody here has run these projects.

## `corrections.json`

- `readUntil`: every project listed until then was read for the tool it replaces.
- `tools`: each tool's name, address and what it is, to finish the sentence "<name> is ...".
- `projects`, by repository:
  - `tool`: the tool it is a Blood version of, by a name in `tools`;
  - `name`: a better name than the repository's;
  - `cleared`: `true` when the word filter held it back and a person found it fine;
  - `whole`: `true` when the packages in its `tools`, `examples` or similar folders are the project itself;
  - `{}` for a repository the search misses. It is listed when it has a Blood package file.
- `leftOut`, by repository: why it is not listed. It stays off the list, also under a new name.

A project's description, stars, licence and access come from its own repository, so change them there.

## Licence

The list is shared under [CC BY 4.0](LICENSE): use it for anything, and name "Blood projects" with a link to this
repository. Each project's name and description belong to its author, and its code has its own licence.
