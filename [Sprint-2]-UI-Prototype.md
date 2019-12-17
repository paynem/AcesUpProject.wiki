**Regular Designs (while user is playing the game):**

[Version 1 (latest version)](https://lh3.googleusercontent.com/R3Fvaij_wqBHsvQJRMwfxlgdO1qtST53K8tbS82hexKsxnfXxTfhY3zEd08cglYFITcSgayw1cKjAZ49iEjXdbqfFSXWv3eCLPkdlWXCmHOqRKU8C3LuUsw37dQiQwYJzCmd5Spl=w2400)

[Version 0](https://lh3.googleusercontent.com/QMR8-LQ3QUL3KBoJYJ6wG7nNUGWin7Sdq_EowbrvrkTcjM23pZ3_0pY6ItnWOco2mTXO6peJ3FQZ9PW7fp-81JoGot-zNCRKorjtcFfhkKnQvNY572tGpZqqzpneIk-Oo_7Uzqs7=w2400)

**Blank Designs (when user first starts game):**

[Version 1 (latest version)](https://lh3.googleusercontent.com/O3IfmH04lfUVKs2IYahUkz0KDldC7ZXb6Qvr_SC34ShcwrdluSGyOZIoX5odtqd5S-yHX0SG32X1hHF81jSqzFyNsLrUpSVxcfUThM-rY4zk6DsvjqNq8kk2JoA_klhG0xg5Fgjs=w2400)

[Version 0](https://lh3.googleusercontent.com/ahIICnRt06QGizUTthGCiUK_CmVR1lfmOsSVe-S35dPW7aoMRGFOcOVFwHzdNthPaqR2XxHKhsuC5aUGE0u6WfLMDLkcHxI-8OtK94HpHyMWRoAAFp-pQgTYWjhTb_P5EgVNG6tH=w2400)

Note: Our game always starts with 4 cards dealt (this is essentially a blank UI with the way our game is designed)

**Error Designs (when user tries to do an illegal move):**

[Version 1a (latest version)](https://lh3.googleusercontent.com/BPL6XUTWnM9W9Qf1IpVao09Lxj5OPoRLu9EPU7Nqv23-RGDTCIZNkSJe5-i7zl5G9MmCsF0B9hi2XYBrp5rW1gXsrbfDM0UvNuukPvyWia1tiNHFY8ztUvyrlOBvaXESx06lClLj2Q=w2400)

[Version 1b (latest version)](https://lh3.googleusercontent.com/9sw-EuxITeBqZ8-zme4BySS6v0PRcnSp6uHq8UlOV9W_v3o0-HVYtk6Q0U1UjEn90pBu3drjpn-RyR1Ml-ZFujQk3fZVhokl57tPsn-CaWEA5WZkZ_OkiAYCIqhAOy9ZwL3JFuKd=w2400)

Note: 1a shows the user doing an illegal move, and 1b shows the UI's response.

[Version 0](https://lh3.googleusercontent.com/NtjKTNLtCKnTfflkJxgVJrolLVGkynf9uw_e-0FSQ1hIMNUwI4JmMwKC0nPWf_tV961_Na-VOosNtiodwtFPvMKp9HhaAU_IQ8R9R3z476Sp10jHt1NT-euTNGhbpVTGX9fNFrGi=w2400)

Note: We studied other online versions of Aces Up, and we noticed that their user interfaces typically do not change when the user makes a bad or incorrect move/play.  The user is just not allowed to make a move if it is illegal (no error windows pop up).  For example, if the user tries to discard a card that isn't eligible to be discarded, then nothing happens.  When it came to this particular issue, we felt it was unnecessary to deviate from the norm, so we stuck with what we perceived to be the standard way of handling incorrect user inputs (which is nothing outside of not allowing it to happen).  Consequently, we used our "Regular UI" image, because that is, well, what the user would see if they tried to do something that was not allowed by the rules of the game.

**Analyzation of the usability of our prototype:**


**Learnability:** _How easy is it for users to accomplish basic tasks the first time they encounter the design?_
_Efficiency: Once users have learned the design, how quickly can they perform tasks?_

Our user interface is incredibly simple.  All the user has to do to deal cards is tap the deal pile with a finger.  If the user wants to discard a card (that is eligible to be discarded), they tap it with their finger (it will then be moved to the success pile).  And, if the user wants to move a card to an empty pile, he/she simply drags the card with their finger to the desired location (an empty pile in this particular instance).  These are all fairly intuitive actions, and should be easy for anybody to quickly figure out with a minimal amount of experimentation.

**Efficiency:** _Once users have learned the design, how quickly can they perform tasks?_

They should be able perform almost any game function with a tremendous amount of speed.  The most complicated action is dragging a card to another pile (every other action requires quick finger taps), so it shouldn't take long for a user to play game

**Memorability:** _When users return to the design after a period of not using it, how easily can they reestablish proficiency?_

The game really only has three actions (deal, discard, and move) so it should take almost no time or effort at all to for the user to reacclimate themselves to the game's controls.  

**Errors:** _How many errors do users make, how severe are these errors, and how easily can they recover from the errors?_

It is likely that users will often try to make illegal moves (trying to discard cards that cannot be discarded, or attempting to move cards to non-empty piles).  This should not be a problem, though, because these errors do not have severe consequences.  All our user interface has to do is prevent the user from making those moves.  

Also, we plan to implement an "Undo" button that will allow the user to reverse a sub-optimal play.  We feel that this will go a long way towards increasing the fun factor of the game by limiting the impact of our users' mistakes.

The only errors that have real consequences are if the user accidentally presses the exit or restart buttons.  We originally thought about adding confirmation windows to those actions, but we decided against it, because each individual game should take so little time to finish that not much is really lost.  Additionally, requiring multiple inputs to complete an action goes against our design philosophy of keeping everything as simple as possible.

**Satisfaction:** _How pleasant is it to use the design?_

Our goal is for our user interface to be as simple and unobtrusive as possible.  The user should derive satisfaction from being able to quickly and efficiently play the game without our UI hindering him or her in any way.

**Prototype Design Notes:**

While discussing how we were going to merge the designs, we decided that our prototype would be primarily based on Jaspreet's user interface.  Michael's design was scrapped, because we felt its button placement was inferior to Jaspreet's (and every other element was virtually identical).  Initially, we were going to incorporate the score and discard counters from Max's user interface into the prototype (this is actually reflected in the version 0 images), but we decided that they made the prototype look too "busy" and also added functionality that was ultimately outside of the scope of the assignment (which we were trying to avoid).  So, in the process of attempting to merge the three designs, we essentially eliminated two of them.