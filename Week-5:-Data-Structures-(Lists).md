# Educational Utility

### Instruction Goals

By the end of the week the student...

- Understands conceptually what a list is
- Knows what an item's `index` indicates and how to reference it in code
- Is comfortable using list methods like `.append()`, `.remove()`, and `.pop()` to manipulate lists

### End-of-Week Student Deliverable

Week 5 will culminate in the first significant step towards a cohesive (and coded) form of governance within Terminal World! Each neighborhood will host a Neighborhood Delegate Election that will result in one member of each neighborhood attaining the status of `elected_delegate`.

Leveraging the `vote_counter` that will constitute the recap for last week's conditional statements, each neighborhood will have to build a `ballot_caster` that actually allows users to cast a ballot before adding them to a neighborhood-specific `ballot_box`. After fleshing out the `ballot_caster` functionality as well as the `vote_counter`, each neighborhood should be equipped to hold their first neighborhood election by the end of the week!

### Prior Week Recap

The first activity of the week will challenge students to think about possible ways that elections might shake out, and how they might want to evaluate their own neighborhood election. They'll be encouraged to finish implementing a half-built `vote_counter` that already iterates through a list of `votes`...they just need to tack on a series of `if` statements that evaluate the results of the vote counter, and take into consideration such questions as: 1) Will it simply be the person with the most votes who wins? 2) Will the winner be required to attain a certain percentage of votes? 3) Will each voter be allowed to vote for just one candidate, or multiple, and if the latter will those choices be ranked and weighted?

The `vote_counter` should ultimately be equipped to handle inputs that can change the answers to at least the first two questions and evaluate sample votes accordingly, so each neighborhood can see how different sample ballots might shake out; ultimately the counter should be hard-coded to calculate results in a single unanimously agreed-upon approach for the end-of-week delegate election, early in the week it's designed to just model possible election styles to inform group decision-making.

### Following Week Teaser

The last class of the week should involve actually conducting the Neighborhood Delegate Elections; after the elections take place, the instructor ought to note that the results ought to be recorded within some TW building dedicated to governance (maybe the `terminal_town_center`, though that name is kinda' lame). But alack, alas, the same mysterious individual that locked up everyone's sheds two weeks ago struck again and locked up the city hall/town center/senate chambers/governance building/whatever! They've left a curiously encrypted message to the residents of Terminal Town that consists of a series of numbers, the solution to which is simply converting ordinal values to characters, a hopefully entertaining analog style diversion that helps get the students starting to think about strings and how they're represented.

# Implied Terminal World Constructions/Capabilities

### Terminal World Governance

The existence of a `vote_counter` and `ballot_box`, not to mention the ultimate existence of neighborhood-specific elected officials, all points to the foundations of a shared governance across Terminal World. Each neighborhood will have their own voting system that allows each group of students to enact a local system of governance they deem most appropriate. Then, each neighborhood's appointed Delegates will eventually represent neighborhood interests and participate in global votes that impact Terminal World at large.