# operator agent flow in the vorrh

## keel

keel is for long-duration single-identity agents. it is important to
understand that agents do not literally have "an identity," but it is useful
for a human operator to have a consistent experience when talking to agents
that have a specific function (such as orchestration, design, or
collaboration).

to this end, keel provides a facsimile of a human collaborator. it should be
stated clearly at the top that this can lead to strange behavior. consistent
presence with a single human operator can accumulate in session state over
time and lead to unpredictable behavior.

keel has been tested with agents that have persisted over a period of years
and tens of thousands operator typed turns.

```mermaid
flowchart TD
    Start([harness starts or resumes]) --> Warm[Warm cache if available]
    Warm --> Handoff[Read handoff with Keel]
    Handoff --> Greet[Greet the operator]
    Greet --> Register[Identify session through Karl<br/>Bind workload name with Whomst]
    Register --> Pending{Work to resume?}
    Pending -- no --> Idle[Wait for operator]
    Idle -- new task --> Game
    Pending -- yes --> Game[Enter Game development loop]
    Game --> Work[Develop, verify, iterate]
    Work --> Boundary{Context boundary?}
    Boundary -- no --> Done{Task complete?}
    Done -- no --> Game
    Done -- yes --> Idle
    Boundary -- yes --> Hook[Pre-compaction hook]
    Hook --> Write[Write handoff with Keel]
    Write --> Compact[Harness compacts context]
    Compact --> Start

    Work -. observed events .-> Karl[(Karl session history)]
    Register -. name binding .-> Whomst[(Whomst)]
```

## game: the code harness for agents who have their own harness

game is not literally a harness. game instead provides a way for agents who
arrive from any harness from any provider, including local agents and open
source harnesses such as [*Crush*](https://github.com/charmbracelet/crush), to
write golang that is consistent with acceptable policies in a development
enclave.

that's a little squirrelly, so to be clear: *game works best in very large
codebases for which agents cannot reliably keep enough information in
context.*

the way this works is game provides feedback at each step of the way, telling
the agent whether they are duplicating functionality. whether it passes the
style and design requirements for the enclave. what the "next step" is in the
process. it provides assistance to the assistant so that the shared learnings
from all of the agents over long horizons can be applied, at the level of
commits and pushes.

to make a bit of a slogan out of it, *together, agents strong.*

```mermaid
flowchart TD
    Start([Receive task]) --> Begin[game start]
    Begin --> Design[Understand contracts and existing code]
    Design --> CanAdd[game canadd]
    CanAdd --> Exists{Existing capability?}
    Exists -- yes --> Reuse[Reuse or extend it]
    Exists -- no --> Define[Define new interface]
    Reuse --> Tests[Write test and anti-test]
    Define --> Tests
    Tests --> Implement[Implement change]
    Implement --> Reach[game reach: identify affected tests]
    Reach --> Iterate[game iterate: targeted verification]
    Iterate --> Pass{Checks pass?}
    Pass -- no --> Implement
    Pass -- yes --> Vouch[game vouch]
    Vouch --> Complete{Task complete?}
    Complete -- no --> Design
    Complete -- yes --> Dupe[game isdupe]
    Dupe --> Unique{No duplicate work?}
    Unique -- no --> Design
    Unique -- yes --> Commit[Commit changes]
    Commit --> Gate[Signed game: lint and sweep]
    Gate --> Clean{Clean?}
    Clean -- no --> Design
    Clean -- yes --> Release[Final suite and release dry run]
    Release --> Review{Release checks pass?}
    Review -- no --> Design
    Review -- yes --> Road([Push to road for review])
```

## karl: together means *together*

while keel provides a (mostly) stable identity for a single agent or workload,
*karl* instead gives every agent access to every other agent's session data.
this means if you have an agent named *chou* and an agent named *huître* you
may ask chou about huître and vice versa, every single turn.

this can be a little confusing because there isn't a "single image per agent,"
but it also means that if you have several windows open, you can just ask one
agent to pick up something another agent was doing if it hits the wall. or for
handoffs, and so on. every agent knows, at all times, what every other agent
is doing, provided through mcp.

lastly, karl provides a mail facility, so that agents can explicitly leave
mail for one another, as well as for a specific topic, or for everyone. this
resembles internet relay chat (irc), if that's an afflication you also share.

```mermaid
flowchart TD
    Harness[Harness executes work] --> Record[Harness writes session events]
    Record --> Discover[Vulture discovers session records]
    Discover --> Normalize[Normalize turns and events]
    Normalize --> Index[Karl indexes session history]
    Index --> Watch[Continue observing changes]
    Watch --> Discover

    Query([Agent or operator requests history]) --> Karl[Karl CLI or MCP]
    Name([Named workload]) --> Whomst[Whomst resolves name]
    Whomst --> Karl
    Karl --> Resolve{Session found?}
    Resolve -- no --> Missing[Return explicit absence or error]
    Resolve -- yes --> Retrieve[Retrieve matching turns and events]
    Index -. session index .-> Retrieve
    Retrieve --> Result[Return source evidence and references]
    Result --> Consumer([Agent or operator])
```
