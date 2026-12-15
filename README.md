# SerpentScope

**Code intelligence for Python over MCP.**

> **Status: in development.** There is no release yet, and nothing to install. Star or watch this repository to
> hear when the first version is out.

## What it is meant to become

SerpentScope is being built as a local [MCP](https://modelcontextprotocol.io) server for Python projects. It will read a
project and let your AI agent ask about its structure instead of searching through files:

- which packages, modules, classes and functions a project has, and where they are declared,
- how they hang together: base classes, imports, and who calls whom,
- and the whole project as one code model, written as a JSON file in the open `codecivitas.model/0.1` format.

Any tool can read that model. [CodeCivitas](https://github.com/gregordadera/CodeCivitas) shows it as a city you can
walk through with your agent, and a Python service can stand next to a TypeScript frontend or a C# backend in the
same world.

## How it will start

The first stage reads the syntax only: packages, modules, classes, functions and their size, with no environment and
no installed libraries needed. Type information and calls follow in later stages. Python without type hints often
leaves open who calls whom; SerpentScope will say so in the model rather than guess.

## Safe with projects you do not trust

Reading a project must never run it. Like every analyzer for CodeCivitas, SerpentScope will:

- never import or execute code of the project, never run `setup.py`, a build backend or a test, and never use the
  project's own interpreter or virtual environment;
- read `pyproject.toml` and similar files as data only;
- read nothing outside the project and write nothing but the model you ask for.

## License

Free and open source under the [Apache License 2.0](LICENSE), like CodeCivitas.
Copyright © 2026 Gregor Dadera.

## Made for CodeCivitas

SerpentScope writes its model for [CodeCivitas](https://github.com/gregordadera/CodeCivitas), which shows code as a city
you can walk through with your AI agent. CodeCivitas lists every analyzer it can show, with its languages and status:
[Where do the facts come from?](https://github.com/gregordadera/CodeCivitas#where-do-the-facts-come-from)
