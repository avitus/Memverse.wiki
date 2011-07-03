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
* Any quiz can be started by a single user at any time

## Proposed solution

* Use [[https://github.com/maccman/juggernaut]] 
* Utilize main verse table

## Rough idea

All users will connect to live-quiz channel
Juggernaut will publish questions at specific intervals ... not yet sure how to do this
Juggernaut will receive responses, score response, and respond with updated scoreboard
Live data can be stored in either Redis or Memcached

## Data structure

### Quiz Table

* t.integer     user_id        -- the quiz creator
* t.string      name
* t.text        description
* t.integer     num_questions  -- total number of questions
* t.datetime    start_time     -- date and time quiz will next start automatically.

### Quiz Questions Table

* t.integer     quiz_id
* t.integer     question_num
* t.string      question_type  -- [ passage, reference, choice ]

* t.integer     passage_id     -- extract either passage or reference for first two types of questions

* t.text        question_text  -- for multiple choice questions
* t.string      answer_a       -- multiple choice answers
* t.string      answer_b
* t.string      answer_c
* t.string      answer_d
* t.string      correct_choice -- e.g. 'b'

### Passage Table (Maybe this is overkill ... we can just store 'Rom 5:1-5' as a passage in the Quiz table and parse as needed)

* t.integer     start_vs       -- Uberverse ID
* t.integer     end_vs         -- Uberverse ID
* t.string      passage        -- readable passage description e.g. Romans 5:1-5

#### Maybe handle passages as follows:

Represent passage as string: 'John 3:16-18' and have a method to parse and return block of text. This is probably the best way and easiest to enter.

