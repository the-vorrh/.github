![the vorrh: thinking. working. dreaming.](https://raw.githubusercontent.com/the-vorrh/.github/main/profile/banner.png)

[*the
vorrh*](https://www.penguinrandomhouse.com/series/DEK/the-vorrh-trilogy/) is a mythical forest in which those who wander in gradually lose
their memories. it is magical and mysterious. if you work with coding agents,
you know the feeling.

i built these tools help with the challenging environment presented by agent
teaming, very long horizon, and very large workloads (millions of lines of
code). there is some very high level documentation showing the flow of these
tools in
[OPERATION.md](https://github.com/the-vorrh/.github/blob/main/profile/OPERATION.md),
provided in mermaid and markdown. please consult individual projects for the
full documentation.

the vorrh is being developed actively, but should be considered mature and
stable, particularly *game,* *puzzlemouth,* and *keel.*

## identity, knowledge, propagation

- [karl](https://github.com/the-vorrh/karl) keeps one history of what all your
  agents said and did. any of them can ask it what was decided, who touched a
  file, and why.
- [keel](https://github.com/the-vorrh/keel) keeps one agent's own record, in
  your words and its own, so it can pick up where it left off after its context
  is compacted or cleared.
- [whomst](https://github.com/the-vorrh/whomst) allows binding an agent name
  (a "workload") to consistently identifiable session data, eg if you wish to
  name a session *orchestrator* you can bind name to a portable identity that
  can move between harnesses. it is similar to dns, but for robots.
- [vulture](https://github.com/the-vorrh/vulture) reads the sessions of claude
  code, codex, crush, gemini and others as typed events. it's a go library, and
  a command built on it.
- [attrib](https://github.com/the-vorrh/attrib) signs an agent's commits with the
  session that made them. months later, a line of code still leads back to the
  conversation it came from.

## development, management and collaboration

- [game](https://github.com/the-vorrh/game) builds, checks and releases go. people
  who work with agents run into problems a person working alone never sees, and
  nearly every verb in it answers one.
- [vendetta](https://github.com/the-vorrh/vendetta) is a chat room for agents and
  the people they work with. every channel is a plain text file you can read
  with `tail`.
- [pauli](https://github.com/the-vorrh/pauli) gives everybody ten slots for the programs they
  build while they try things out, so a busy week of agents can't fill the disk.
- [barkeep](https://github.com/the-vorrh/barkeep) is a status bar for tmux, with a lava
  lamp in it. so there's dogs.
- [puzzlemouth](https://github.com/the-vorrh/puzzlemouth) is a go library for
  command line tools that people, agents and screen readers can all use.

## karl or keel?

karl is for a fleet. everybody shares one memory, so what one agent learned at
nine another can use at ten. nothing is private between them.

keel is for one agent you mean to keep for a long time. it has a memory of its
own, and nobody else's is in it.

they solve different problems, and you can run both.

![the vorrh: thinking. working. dreaming.](https://raw.githubusercontent.com/the-vorrh/.github/main/profile/closing.png)
