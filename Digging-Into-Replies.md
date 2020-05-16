The tweets subcommand can attempt to look at replies to a particular tweet. This functionality is not too reliable due to the large amount of tweets handled by the platform. Due to restrictions in the free API, it will not be able to retrieve a whole lot of content for older or high-traffic tweets.

In the example below, I look at a [certain tweet](https://twitter.com/ChristopherA/status/1261454210094313473) by Christopher Allen.

`$ nucoll tweets -p 1261454210094313473 ChristopherA`

The resulting `ChristopherA.dat` contains two rows.

```
#CreatedAt,ID,User,Text,InReplyToTweet,InReplyToUser,InReplyToScreenName,RetweetCount,FavoriteCount
Sat May 16 11:04:21 +0000 2020,1261613451073519616,@CarstenStoecker,@ChristopherA @washingtonpost Even worse: @Google &amp; @Apple sold their big tech #COVID solution here to #German… https://t.co/R4no4Gy0M9,1261454210094313473,594103,ChristopherA,0,0
Sat May 16 00:36:58 +0000 2020,1261455566209191936,@ChristopherA,This is from https://t.co/9BPTpucx8z My response to this is that neither governments nor multinational corporations… https://t.co/x9oDlLboai,1261454210094313473,594103,ChristopherA,0,5
```