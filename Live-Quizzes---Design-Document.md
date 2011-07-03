# Live Quiz Design Spec

## Scope

* Real-time and synchronous (possibly allow for answering of prior questions, but only one answer per question)
* Support for up to 200 simultaneous users
* Three types of questions: a) Ref -> Passage b) Passage -> Ref c) 4-way multiple choice
* Support for multiple translations based on chosen translation from user.
* Live Scoreboard
* Automated scoring according to Bible Bee rules
* Chat
* Completely automated i.e. no need for Quiz master at time of quiz

## Proposed solution

* Use [[https://github.com/maccman/juggernaut]] 
* Utilize main verse table

## Rough idea

All users will connect to live-quiz channel
Juggernaut will publish questions at specific intervals ... not yet sure how to do this
Juggernaut will receive responses, score response, and respond with updated scoreboard

