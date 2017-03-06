select pt.CreatedAt, pt.InfluencerTwitterAccountId, REPLACE(REPLACE (ts.StatusText, CHAR(13), ''), CHAR(10), '')AS tweettext
from [irm_data].[dbo].[ProgTweetQueryMatches] ptqm
inner join irm_data.dbo.ProgTweets pt on pt.id = ptqm.ProgTweetId
inner join irm_data.dbo.tweetstatuses ts on pt.TweetId = ts.TweetId
inner join irm_domain.dbo.influencertwitteraccounts ita on ita.id=pt.InfluencerTwitterAccountId
inner join irm_domain.dbo.influencertagsX it on it.influencerid=ita.influencer_id
WHERE ptqm.QueryDefinitionId = 19614
and pt.ProgrammeId = 479
and it.tag in ('MS No Assets 300 - Developer')
and pt.createdat > '2016-03-29 07:00' and pt.createdat < '2016-04-02 07:00'
order by pt.createdat
