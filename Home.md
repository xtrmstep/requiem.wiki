All list of components:
- [[Crawler]] – crawl the web. [Repository](https://github.com/xtrmstep/FhdCrawler)
- [[HTML Queue]]
- [[Url Queue]] – url queue for crawling
- [Settings Service](https://github.com/xtrmstep/Requiem.SettingsService/wiki), [API](http://requiemsettingsapi.azurewebsites.net/swagger/ui/index) – provide settings to analizer and crawler 
- [[Analyzer]] – analyze likes, comments and other data which shows how a content is interesting
- [[Raw Data Queue]]
- [[Content Builder]] – use data from analyze and user activity to build a prepared data for views
- [[Client API]] – provides API to get data for views
- [[User Activity Listener]] – aggregate activity from views
- [[Statistic Data Queue]]
- [[Relevance Calculator]]

Topology schema:
![topology](https://dl.dropboxusercontent.com/u/66359984/github-wiki/requiem/home-topology.png)