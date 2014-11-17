## General insights
- only a few questions (1551) contain multiple bounties whereas 89478 question got a single bounty
- only a small part of the community can actually be considered active
- bounty feature introduced 01-27-09

## Queries

### Number of bounties per BountyAmount
http://data.stackexchange.com/stackoverflow/query/245270/distribution-of-bounty-amount

```SQL
SELECT BountyAmount, COUNT(*) bounties
         FROM Votes
         WHERE BountyAmount IS NOT NULL AND VoteTypeId = 8 -- BountyStart
         GROUP BY BountyAmount
ORDER BY BountyAmount
```

### Distribution of bounties over tags
http://data.stackexchange.com/stackoverflow/query/245271/distribution-of-bounties-over-tags

```SQL
-- Shows the distribution of bounties over all the tags

SELECT TagName, 
       Count(BountyAmount) nrOfBounties, 
       SUM(BountyAmount) bountyHeight,
       AVG(BountyAmount) avgBounty
       
FROM
       (SELECT VoteTypeId, BountyAmount, TagName FROM Votes v
       INNER JOIN PostTags m
       ON v.PostId = m.PostId
       INNER JOIN Tags t
       ON m.TagId = t.Id
       ) AS P
WHERE BountyAmount IS NOT NULL AND VoteTypeId = 8 -- BountyStart 
GROUP BY TagName
ORDER BY nrOfBounties DESC
```

### Questions with multiple bounties
http://data.stackexchange.com/stackoverflow/query/245274/questions-that-received-a-lot-of-bounty

```SQL
-- Shows all questions that received more than one bounty

SELECT PostId, bounties, amount 
FROM (
  SELECT PostId, 
         COUNT(BountyAmount) bounties, 
         SUM(BountyAmount) amount 
  FROM Votes
  WHERE BountyAmount IS NOT NULL AND VoteTypeId = 8 -- BountyStart
  GROUP BY PostId
) AS B
WHERE bounties > 1
ORDER BY amount DESC
```

### Subscribers for a tag

http://data.stackexchange.com/stackoverflow/query/245282/subscribers-for-a-tag

```SQL
-- Shows how many users have answered on a certain tag in the last xxx days

SELECT TagName, Count(Id) numUsers FROM
(SELECT t.TagName, u.Id, MIN(DATEDIFF(DAY, answer.CreationDate, GETDATE())) AS DayDiff FROM Users u
      INNER JOIN Posts answer 
        ON u.Id = answer.OwnerUserId
      INNER JOIN Posts question
        ON answer.ParentId = question.Id
      INNER JOIN PostTags m
        ON question.Id = m.PostId
      INNER JOIN Tags t
        ON m.TagId = t.Id
   GROUP BY t.TagName, u.Id) AS X
WHERE DayDiff <= ##MaxDayDiff:int?30##
GROUP BY TagName
ORDER BY numUsers DESC
```