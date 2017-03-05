
_Note: To change date parameter_ 

```
select count(pt.id) from 
irm_data.dbo.progtweets pt with (nolock)
inner join irm_data.dbo.ProgTweetQueryMatches ptqm with (nolock) on pt.Id = ptqm.ProgTweetId
inner join irm_domain.dbo.influencertwitteraccounts ita with (nolock) on ita.Id=pt.InfluencerTwitterAccountId and pt.ProgrammeId=ita.ProgrammeId
inner join irm_domain.dbo.TaggedInfluencers ti with (nolock) on ti.influencerid=ita.influencer_id
inner join irm_domain.dbo.InfluencerTags it with (nolock) on it.id=ti.influencertagid
where pt.ProgrammeId=539
and ptqm.querydefinitionid = 26167
and ((pt.createdat >= '2014-04-21 23:00' AND pt.CreatedAt <= '2014-04-28 22:59:00') )
```