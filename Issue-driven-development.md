There are many approaches on how to do development: Just-do-it-development, test-driven-development, ... and issue driven development. We decided to go for issue driven development for a very simple reason: Automated changelogs

# What does that mean to me (a contributor)
1. Before committing, make sure that there is an issue for what you just did and if there isn't, create one.
_Please create issues carefully and use labels as required as this has a direct influence on the changelog. Mark bugs as bugs and features and enhancements as enhancements._
2. Reference the issue id in the commit message like so `[#12] Worked on new design` or simply `Fixed #13` if you just fixed a bug.
That's it!
Travis is configured in such a way that it will auto-commit the changelog every time someone pushes something to the repo. That means that if you push something, you need to pull some moments later to get the latest changelog and to be able to push again.