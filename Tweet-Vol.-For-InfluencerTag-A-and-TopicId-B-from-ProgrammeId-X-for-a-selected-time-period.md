### This scripts gives the volume of tweets for influencer tag A and TopicId B within a programme X for a specific time period. Date is inserted as YYYY-MM-DD, ideally add time?

In the declared parameters user has to select:

* Starting and ending date in YYYY-MM-DD format (ideally YYYY-MM-DD HH:MM:SS, left to check!)
* Programme Id
* Topic Id
* Influencer Tag

The script counts the tweets posted by one or more influencer tags on one or more topic ids within the selected programme. 

5. To select a list of topicids, separate them by comma as below:

 ```
 DECLARE @TOPICID NVARCHAR(MAX)='26167, 26168'
 ```

1. To select more than one influencer tags (e.g. Analyst, Journalist) separate them by comma as below:

 ```
 DECLARE @INFLUENCERTAG NVARCHAR(MAX) = 'ANALYST, JOURNALIST'
 ```

### Code:
```
DECLARE @STARTDATE BIGINT = DBO.FIRSTTWEETOFDAY('2017-01-01 00:00:00')
DECLARE @ENDDATE BIGINT = DBO.FIRSTTWEETOFDAY('2017-01-02 00:00:00')
DECLARE @PROGRAMMEID INT = 539
DECLARE @TOPICID NVARCHAR(MAX) = '26167'
DECLARE @INFLUENCERTAG NVARCHAR(MAX) = 'ANALYST'

SELECT COUNT(PT.ID) FROM 
IRM_DATA.DBO.PROGTWEETS PT WITH (NOLOCK)
INNER JOIN IRM_DATA.DBO.PROGTWEETQUERYMATCHES PTQM WITH (NOLOCK) ON PT.ID = PTQM.PROGTWEETID
INNER JOIN IRM_DOMAIN.DBO.INFLUENCERTWITTERACCOUNTS ITA WITH (NOLOCK) ON ITA.ID=PT.INFLUENCERTWITTERACCOUNTID AND PT.PROGRAMMEID=ITA.PROGRAMMEID
INNER JOIN IRM_DOMAIN.DBO.TAGGEDINFLUENCERS TI WITH (NOLOCK) ON TI.INFLUENCERID=ITA.INFLUENCER_ID
INNER JOIN IRM_DOMAIN.DBO.INFLUENCERTAGS IT WITH (NOLOCK) ON IT.ID=TI.INFLUENCERTAGID
WHERE PT.PROGRAMMEID = @PROGRAMMEID
AND PTQM.QUERYDEFINITIONID = (SELECT [int] FROM dbo.StringToTableOfInts(@TOPICID,','))
AND IT.NAME = ( SELECT LTRIM(RTRIM( [STRING])) FROM DBO.STRINGTOTABLEOFSTRINGS( @INFLUENCERTAG, ',') )
AND ((PT.TWEETID >= @STARTDATE AND PT.TWEETID <= @ENDDATE) )
```