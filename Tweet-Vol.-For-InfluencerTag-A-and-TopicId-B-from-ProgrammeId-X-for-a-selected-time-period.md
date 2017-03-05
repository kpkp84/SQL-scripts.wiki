### This scripts gives the volume of tweets for influencer tag A and TopicId B within a programme X for a specific time period. Date is inserted as YYYY-MM-DD, ideally add time?

In the declared parameters user has to select:

* Starting and ending date in YYYY-MM-DD format (ideally YYYY-MM-DD HH:MM:SS, left to check!)
* Programme Id
* Topic Id
* Influencer Tag

The script is by default looking to all topics within the selected programme. It allows you though to limit your search to one or more topics, or one or more topic tags. To do that you have to change the way the parameter is declared in the first lines of code as below:
 
5. To select a single topic (e.g. Languages/ Tools - Microsoft)

 ```
 DECLARE @Topics NVARCHAR(MAX)='Languages/ Tools - Microsoft'
 DECLARE @TopicTags NVARCHAR(MAX)=null
 ```

1. To select more than one topics (e.g. Languages/ Tools - Microsoft, Game Development - Microsoft)

 ```
 DECLARE @Topics NVARCHAR(MAX)='Languages/ Tools - Microsoft, Game Development - Microsoft'
 DECLARE @TopicTags NVARCHAR(MAX)=null
 ```

1. To select a single topic tag (e.g. Microsoft)

 ```
 DECLARE @Topics NVARCHAR(MAX)=null
 DECLARE @TopicTags NVARCHAR(MAX)='Microsoft'
 ```

1. To select more than one topic tags (e.g. Microsoft, Competitor)

 ```
 DECLARE @Topics NVARCHAR(MAX)=null
 DECLARE @TopicTags NVARCHAR(MAX)='Microsoft, Competitor'
 ```

### Code:
```
DECLARE @STARTDATE BIGINT = DBO.FIRSTTWEETOFDAY('2017-01-01')
DECLARE @ENDDATE BIGINT = DBO.FIRSTTWEETOFDAY('2017-01-02')
DECLARE @PROGRAMMEID INT = 539
DECLARE @TOPICID INT = 26167
DECLARE @INFLUENCERTAG NVARCHAR(MAX) = 'ANALYST'

SELECT COUNT(PT.ID) FROM 
IRM_DATA.DBO.PROGTWEETS PT WITH (NOLOCK)
INNER JOIN IRM_DATA.DBO.PROGTWEETQUERYMATCHES PTQM WITH (NOLOCK) ON PT.ID = PTQM.PROGTWEETID
INNER JOIN IRM_DOMAIN.DBO.INFLUENCERTWITTERACCOUNTS ITA WITH (NOLOCK) ON ITA.ID=PT.INFLUENCERTWITTERACCOUNTID AND PT.PROGRAMMEID=ITA.PROGRAMMEID
INNER JOIN IRM_DOMAIN.DBO.TAGGEDINFLUENCERS TI WITH (NOLOCK) ON TI.INFLUENCERID=ITA.INFLUENCER_ID
INNER JOIN IRM_DOMAIN.DBO.INFLUENCERTAGS IT WITH (NOLOCK) ON IT.ID=TI.INFLUENCERTAGID
WHERE PT.PROGRAMMEID = @PROGRAMMEID
AND PTQM.QUERYDEFINITIONID = @TOPICID
AND IT.NAME = @INFLUENCERTAG
AND ((PT.CREATEDAT >= @STARTDATE AND PT.CREATEDAT <= @ENDDATE) )
```