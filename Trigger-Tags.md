For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` java
ApiClient client = Postmark.getApiClient(<server token>);
```


Create tag matcher

``` java
TagMatcher matcher = new TagMatcher();
matcher.setMatchName("taginoDva2322haha");
matcher.setTrackOpens(true);
matcher = client.createTriggerTag(matcher);
Integer tagId = matcher.getId();
``` 

Get tag matcher details

``` java
matcher = client.getTriggerTag(tagId);
System.out.println(matcher.getMatchName());
``` 

Update tag matcher
``` java
matcher.setTrackOpens(false);
matcher = client.setTriggerTag(tagId, matcher);
``` 

Delete tag matcher

``` java
String response = client.deleteTriggerTag(tagId);
``` 

List tag matchers

``` java
TagMatchers matchers = client.getTriggerTags(Parameters.init().build("count",1).build("offset",0));
System.out.println(matchers.getTags().get(0).getId());
``` 