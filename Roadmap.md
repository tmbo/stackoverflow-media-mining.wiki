## Goal
Predict the time of answer after a bounty was set

## 1. Bounty statistics:
- collect all bounty Q + A
- Calculate data:
  - avg. bounty height / distribution
  - avg. bounty time
  - avg. bounty retrieval
  - development of # bounties with # of questions
  - distribution over tags

## 2. Statistical comparison
- Random sample of non-bounty questions
- Compare + significance test on features, e.g.
  - % of accepted answers
  - avg. user rep (questioner, answerer)
  - avg. number of favorites
  - length of question / has code / number of tags
  - avg. number of votes
  - sum of all votes (including both Q and A) 
  - avg. number of answers / comments
  - "score" of questions
    - problems with popularity?
    - #up-votes - #down-votes (Want a good answer, ask a good question first)
  - "score" of answers

### 2.1 Bounty Feature analysis
- Boolean has Bounty?
- Amount of Bounty
- Creator of Bounty
  - Questioneer ?
  - Feature of bounty creator
- Number of answers at the time of bounty creation

## 3. Bounty prediction
- Pre: given question and answers and bounty date
- Pred: If the question gets answered in a specific time frame t
- Roadmap:
  - Kurzes intro zu SO
  - prepare DB
  - select features
  - setup SVM
  - Focus 7min on plan
  - 3min for features