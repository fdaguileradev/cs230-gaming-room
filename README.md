# The Gaming Room — Software Design Document

This repository contains the completed software design document I created for The Gaming Room, a client of Creative Technology Solutions (CTS), across CS 230: Operating Platforms.

**File:** `CS230_Project_Three_Software_Design.docx`

## Reflection

**Summarize the client and their software requirements.**

The client was The Gaming Room, a company that had built a party-style guessing game called Draw It or Lose It, similar to the classic show Win, Lose or Draw, but only as a native Android app. They wanted to expand the game to a web-based, cross-platform application so it could run on Windows, Mac, Linux, and mobile devices instead of being limited to one platform. Their core software requirements were that a game could have one or more teams, each team could have multiple players, game and team names had to be unique so users could check name availability, and only one instance of a given game could exist in memory at a time, enforced through unique identifiers for every game, team, and player.

**What did you do particularly well in developing this documentation?**

I think the strongest part of the document is the Domain Model section, where I connected the UML class diagram directly back to the client's stated requirements instead of just describing the boxes and arrows. I was able to explain how giving Game, Team, and Player a shared Entity base class (inheritance), keeping every field private with only getters exposed (encapsulation), and enforcing the Singleton and Iterator patterns in GameService all mapped to specific things the client asked for, like uniqueness checks and having only one game engine instance in memory. Tying the technical design language back to plain business requirements is exactly what a client-facing design document needs to do.

**What about the process of working through a design document did you find helpful when developing the code?**

Working through the document before touching the code made the implementation almost mechanical by the time I got to it. Once the UML diagram and design constraints were written out, I already knew that Entity needed a protected constructor, that Game and Team both needed an internal List and an add method using the Iterator pattern to check for duplicate names, and that GameService needed a private constructor and a static getInstance() method for the Singleton. Having that laid out ahead of time meant I wasn't making structural decisions while also trying to get the code to compile, which cut down on rework.

**If you could revise one part of your work, what would you pick, and how would you improve it?**

I'd go back and be more explicit earlier in the Evaluation and Recommendations sections about how the in-memory GameService Singleton would need to change once the application scales past one server. As written, the design correctly identifies Linux and a REST API architecture as the right direction, but the single-instance-in-memory design that satisfies the client's "only one instance of a game in memory" requirement on one server would actually become a liability across multiple horizontally scaled servers, since each server would have its own separate memory. I did address this in the Distributed Systems section by recommending the shared state move into a database, but I'd like to have flagged that tension the moment I first designed the Singleton, rather than only resolving it in a later assignment.

**How did you interpret the user's needs and implement them into your software design? Why is it important to consider user needs when designing?**

I treated every requirement the client gave in the scenario, unique names, single game instance, multiple teams and players, as a constraint the object model had to satisfy, not just a feature to remember. That's why the Iterator pattern shows up in addGame(), addTeam(), and addPlayer(): it's the direct mechanism that enforces "names must be unique." Considering user needs this closely matters because a design that is technically clean but doesn't actually enforce the client's business rules isn't useful to them, no matter how well-structured the code is. The client doesn't care about design patterns for their own sake; they care that two teams can never accidentally end up with the same name.

**How did you approach designing software? What techniques would you use in the future for a similar application?**

I worked from the outside in: start with what the client explicitly asked for, translate that into a UML domain model, identify which design patterns naturally satisfy each requirement, and only then write the code against that model. For a similar project in the future, I'd keep using that same sequence, requirements first, then a class diagram, then implementation, but I'd also try to sketch out the deployment and scaling picture (server architecture, data storage, distributed access) earlier in the process rather than treating it as a separate later step, since the DriverPass/Gaming Room work made it clear that a design decision made early (like an in-memory Singleton) can have consequences for architecture decisions made much later.
