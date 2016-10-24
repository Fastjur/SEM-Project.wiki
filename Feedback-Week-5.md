Group -1 - Sprint 4

# General
- 


# Assignment
## Overall
- 


## Exercise 1

**Part 1 (5/5)**

- 

**Part 2 (5/5)**

- 

**Part 3 (5/5)**

- 

## Exercise 2

**Part 1 (18/22)**

- When running a edited level I get
- Exception in thread "Thread-3" java.lang.NullPointerException
-         at net.liquidpineapple.pang.screens.LevelIterator.loadArrayIde(LevelIterator.java:89)
-         at net.liquidpineapple.pang.screens.LevelIterator.initArray(LevelIterator.java:127)
-         at net.liquidpineapple.pang.screens.UserCreatedLevels.<init>(UserCreatedLevels.java:15)
-         at net.liquidpineapple.pang.screens.LevelEditor.playGame(LevelEditor.java:125)
-         at net.liquidpineapple.pang.screens.LevelEditor.doUpdate(LevelEditor.java:88)
-         at net.liquidpineapple.pang.Application.lambda$start$0(Application.java:118)
-         at java.lang.Thread.run(Thread.java:745)

**Part 2 (8/8)**

- 


## Exercise 3

**Part 1 (5/22)**

- Same with other
- Exception in thread "Thread-3" java.lang.NullPointerException
-         at net.liquidpineapple.pang.screens.LevelIterator.loadArrayIde(LevelIterator.java:89)
-         at net.liquidpineapple.pang.screens.LevelIterator.initArray(LevelIterator.java:127)
-         at net.liquidpineapple.pang.screens.SinglePlayerLevels.<init>(SinglePlayerLevels.java:15)
-         at net.liquidpineapple.pang.objects.buttons.SinglePlayerButton.onClick(SinglePlayerButton.java:33)
-         at net.liquidpineapple.pang.objects.buttons.Button.doUpdate(Button.java:43)
-         at net.liquidpineapple.pang.screens.Screen.doUpdate(Screen.java:58)
-         at net.liquidpineapple.pang.Application.lambda$start$0(Application.java:118)
-         at java.lang.Thread.run(Thread.java:745)

**Part 2 (8/8)**

- 


# Sprint Management
## Tasks

**Definition (20/20)**

- 

**Splitting (15/15)**

- 

**Responsibility (10/10)**

- 


## Learning from history

**Estimation (15/15)**

- 

**Prioritization (15/15)**

- 

**Reflection (15/15)**

- 


# Code Evolution Quality
## Code Change Quality (15/25)
- XmlHandler
  - Where to start….
  - Why use XML at all?
  - Why not use GSON?
    - Fixes all your problems here.
- NumberToken is better, but you might want to think about a texture loader here, for easy chaning of the textures (changing of the path for images)
- Use an enum for AudioSystem.playEffect?
- LevelEditor
  - You might want to refactor this heavily
- src/main/resources/images/insane.png Thats lacist
- PowerMockito is not a good thing
- Q: Why do you need to pass the config location
## Code change readability

**Formatting (2/3)**

- 

**Naming (5/5)**

**Comments (5/5)**


## Continuous Integration

**Building (5/5)**

- 

**Testing (16/20)**

- Woop


## Tooling (5/5)
- 


## Pull Requests

**Branching (/10)**

- Naming
- SemVer for tags

**Code Review (19/22)**

- Still way to many names of branches
- [**Zerochaosz**](https://github.com/Zerochaosz), put fixes into description, not in title. Putting it in the title is ugly and does nothing.
- The level editor PR changes 21 files. At that time you might want to think about splitting creating pr’s on your multiplayer branch, so it is easier to see what changes what. See my ugly drawing below
https://d2mxuefqeaa7sj.cloudfront.net/s_A643A38047B0D5AD4F5B71EF371CC20377B0D9B4266EE304F5CF53D1F0D9D3E3_1477141590815_PRonPR.png






