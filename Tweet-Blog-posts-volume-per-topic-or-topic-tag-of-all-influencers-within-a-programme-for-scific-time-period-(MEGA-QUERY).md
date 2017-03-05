### This scripts gives the volume of tweets and blog post in separate tables per influencer within a programme for a specific time period.

In the declared parameters user has to select:

* Programme ID
* Topic Name and Topic Tag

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
DECLARE @Programmeid INT = 521
DECLARE @FromDate DATE = '2017-01-01 00:00:00'
DECLARE @ToDate DATE = '2017-01-31 23:59:00'
DECLARE @Topics NVARCHAR(MAX)=null
DECLARE @TopicTags NVARCHAR(MAX)='all_tags'

---------------------------TWEETS-------------------------
-------------------------------------------------------------
IF OBJECT_ID('tempdb..#TopicIds') IS NOT NULL DROP TABLE #TopicIds;
CREATE TABLE #TopicIds (TopicId INT, [Version] INT, Label NVARCHAR(128))
SET @ToDate = DATEADD( Day, 1, @ToDate )

IF @Topics IS NOT NULL
BEGIN
       INSERT INTO #TopicIds
       SELECT Id, [Version], Name 
       FROM dbo.QueryDefinitions WHERE OwningProgramme_Id = @Programmeid
       AND (@Topics = 'ALL_TOPICS' OR Name IN ( SELECT LTRIM(RTRIM( [String])) FROM dbo.StringToTableOfStrings( @Topics, ',') ))
END

IF @TopicTags IS NOT NULL
BEGIN
       INSERT INTO #TopicIds
       SELECT ttx.TopicId, qd.[Version], ttx.Tag
       FROM dbo.TopicTagsX ttx INNER JOIN dbo.QueryDefinitions qd ON ttx.TopicId = qd.Id 
       WHERE qd.OwningProgramme_Id = @Programmeid 
       AND (@TopicTags='ALL_TAGS' OR  ttx.Tag IN ( SELECT LTRIM(RTRIM( [String])) FROM dbo.StringToTableOfStrings( @TopicTags, ',') ))
END


DECLARE @cols AS NVARCHAR(MAX),
    @query  AS NVARCHAR(MAX);

SET @cols = STUFF((SELECT distinct ',' + QUOTENAME(Label) 
            FROM #TopicIds
            FOR XML PATH(''), TYPE
            ).value('.', 'NVARCHAR(MAX)') 
        ,1,1,'')


set @query = 'SELECT Name, ' + @cols + ' from 
            (
SELECT i.Name Name, ti.Label, pt.ProgTweetId
FROM Influencers i WITH (NOLOCK)
inner join influencertwitteraccounts ita with (nolock) on i.id=ita.influencer_id
INNER JOIN chartpit.dbo.TweetMatches_'+CAST(@Programmeid AS VARCHAR)+' pt WITH (NOLOCK) ON ita.Id = pt.InfluencerTwitterAccountId
INNER JOIN #TopicIds ti ON pt.TopicId = ti.TopicId AND pt.[Version] = ti.[Version]
WHERE ita.ProgrammeId = '+CAST(@Programmeid AS VARCHAR)+' AND pt.CreatedAtHour >= '''+CAST(@FromDate AS VARCHAR)+
''' AND pt.CreatedAtHour < '''+CAST(@ToDate AS VARCHAR)+''' 
           ) x
            PIVOT 
            (
                 count(ProgTweetId)
                FOR Label in (' + @cols + ')
            ) p '

execute(@query)
------------------------------------------------
--------------------DOCS-------------------------


IF OBJECT_ID('tempdb..#TopicIds1') IS NOT NULL DROP TABLE #TopicIds1;
CREATE TABLE #TopicIds1 (TopicId1 INT, [Version1] INT, Label1 NVARCHAR(128))
SET @todate = DATEADD( Day, 1, @todate )

IF @topics IS NOT NULL
BEGIN
       INSERT INTO #TopicIds1
       SELECT Id, [Version], Name 
       FROM dbo.QueryDefinitions WHERE OwningProgramme_Id = @programmeid
       AND (@topics = 'ALL_TOPICS' OR Name IN ( SELECT LTRIM(RTRIM( [String])) FROM dbo.StringToTableOfStrings( @topics, ',') ))
END

IF @topictags IS NOT NULL
BEGIN
       INSERT INTO #TopicIds1
       SELECT ttx.TopicId, qd.[Version], ttx.Tag
       FROM dbo.TopicTagsX ttx INNER JOIN dbo.QueryDefinitions qd ON ttx.TopicId = qd.Id 
       WHERE qd.OwningProgramme_Id = @programmeid
       AND (@topictags='ALL_TAGS' OR  ttx.Tag IN ( SELECT LTRIM(RTRIM( [String])) FROM dbo.StringToTableOfStrings( @topictags, ',') ))
END


DECLARE @cols1 AS NVARCHAR(MAX),
    @query1  AS NVARCHAR(MAX);

SET @cols1 = STUFF((SELECT distinct ',' + QUOTENAME(Label1) 
            FROM #TopicIds1
            FOR XML PATH(''), TYPE
            ).value('.', 'NVARCHAR(MAX)') 
        ,1,1,'')


set @query1 = 'SELECT Name, ' + @cols1 + ' from 
            (
SELECT i.Name Name, ti1.Label1, pt.ProgDocId
FROM Influencers i WITH (NOLOCK)
inner join influencerwebsites iw with (nolock) on i.id=iw.influencer_id
INNER JOIN chartpit.dbo.DocMatches_'+CAST(@programmeid AS VARCHAR)+' pt WITH (NOLOCK) ON iw.Id = pt.InfluencerWebsiteId
INNER JOIN #TopicIds1 ti1 ON pt.TopicId = ti1.TopicId1 AND pt.[Version] = ti1.[Version1]
WHERE iw.ProgrammeId = '+CAST(@programmeid AS VARCHAR)+' AND pt.PageDateHour >= '''+CAST(@fromdate AS VARCHAR)+
''' AND pt.PageDateHour < '''+CAST(@todate AS VARCHAR)+''' 
         ) x
            PIVOT 
            (
                 count(ProgDocId)
                FOR Label1 in (' + @cols1 + ')
            ) p '

execute(@query1)
```