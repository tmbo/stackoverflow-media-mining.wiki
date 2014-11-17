## General insights
- only a few questions (1551) contain multiple bounties whereas 89478 question got a single bounty
- only a small part of the community can actually be considered active
- bounty feature introduced 01-27-09

## Queries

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