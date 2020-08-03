All plugins should take one param: `config: Config = ConfigFactory.empty` from `com.typesafe.config` package

All plugins must extend some of base plugins: `BaseContentPlugin`, `BaseFeedPlugin`, `BasePublishPlugin`, or `BaseSitePlugin`
  
1. use `BaseContentPlugin` if you want to redefine display information about content, for example, include youtube video

2. use `BaseFeedPlugin` if you want to fetch information from a source which not support RSS or atom (emails, twitter...)

3. use `BasePublishPlugin` if you won't publish you favorite post into 3td party system (pocket, twitter)

4. use `BaseSitePlugin` as combine 1 and 2
  
