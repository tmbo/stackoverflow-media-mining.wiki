### Find amount of answers before a bounty is placed and how many time this is the case:
```SQL
select AnswersBeforeBounty.AnswerCount, Count(*) from 
(select Count(*) as AnswerCount from active_posts as AP, posts as ANS, start_bounties as SB Where
ANS.ParentId = AP.id AND 
SB.PostId = AP.id AND
TIMESTAMPDIFF(MINUTE, ANS.CreationDate, SB.CreationDate) > 0
GROUP BY AP.id) as AnswersBeforeBounty
group by AnswerCount
```

| Answers before Bounty | Occurences |
|-------------|----------|
| 1           | 23687    |
| 2           | 8271     |
| 3           | 3174     |
| 4           | 1417     |
| 5           | 629      |
| 6           | 329      |
| 7           | 189      |
| 8           | 131      |
| 9           | 74       |
| 10          | 61       |
| 11          | 47       |
| 12          | 27       |
| 13          | 22       |
| 14          | 17       |
| 15          | 12       |
| 16          | 15       |
| 17          | 9        |
| 18          | 9        |
| 19          | 12       |
| 20          | 2        |
| 21          | 8        |
| 22          | 6        |
| 23          | 6        |
| 24          | 4        |
| 25          | 5        |
| 26          | 2        |
| 27          | 3        |
| 28          | 2        |
| 29          | 5        |
| 30          | 1        |
| 31          | 1        |
| 32          | 2        |
| 33          | 4        |
| 34          | 2        |
| 36          | 2        |
| 37          | 2        |
| 41          | 1        |
| 44          | 1        |
| 47          | 1        |
| 48          | 1        |
| 51          | 1        |
| 52          | 1        |
| 53          | 2        |
| 54          | 1        |
| 64          | 1        |
| 68          | 1        |
| 71          | 1        |
| 72          | 1        |
| 74          | 1        |
| 82          | 1        |
| 99          | 1        |
| 163         | 1        |
| 211         | 1        |

### Average time before a bounty was placed

```SQL
SELECT AVG(TIMESTAMPDIFF(MINUTE, q.CreationDate, b.StartDate)) FROM active_posts AS q, bounties as b 
WHERE q.id = b.QuestionId
```
= 71265.2936 Minutes ~ 49,5 Days