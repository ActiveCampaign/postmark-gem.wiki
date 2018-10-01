You can retrieve many different statistics by API. Here are couple of examples on how statistics retrieval can be used.

For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` ruby
server_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::ApiClient.new(server_token)
```

**Listing outbound statistics**

Retrieve the total number of Sent, Opened, Bounced, etc emails for the time period.

``` ruby
client.get_stats_totals(tag: 'welcome', fromdate: '2015-09-01', todate: '2015-09-30')

# => {  :sent=>5234,  :bounced=>35 ... }
```

List sent email statistics.

``` java
// stats sent
OutboundSendStats statsSent = client.getOutboundSendStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsSent.getDays());
```

List bounced email statistics.

``` java
// stats bounce
OutboundBounceStats statsBounce = client.getOutboundBounceStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsBounce.getDays());
```

List spam email statistics.

``` java
// stats spam
OutboundSpamStats statsSpam = client.getOutboundSpamStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsSpam.getDays());
```

List clicked email statistics.

``` java
// stats tracked
OutboundTrackedStats statsTracked = client.getOutboundTrackedStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsTracked.getDays());
```

List opened email statistics.

``` java
// stats opens
OutboundOpenStats statsOpens = client.getOutboundOpenStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsOpens.getDays());
```

List opened platforms email statistics.

``` java
// stats open platforms
OutboundOpenPlatformStats statsOpenPlatoforms = client.getOutboundOpenPlatformStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsOpenPlatoforms.getDays());
```

List email open clients statistics.

``` java
// stats open clients
HashMap statsOpenClient = client.getOutboundOpenClientStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsOpenClient.get("Days"));
```

List email open read time statistics.

``` java
// stats open read times
HashMap statsOpenReadTimes = client.getOutboundOpenReadTimes(Parameters.init().build("fromDate", lastYear));
System.out.println(statsOpenReadTimes.get("Days"));
```

List email click detailed statistics.

``` java
// stats clicks
OutboundClickStats statsClicks = client.getOutboundClickStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsClicks.getDays().get(0).getClicks());
```

List email click browser usage statistics.

``` java
// stats clicks
HashMap statsClicksBrowserUsage = client.getOutboundClickBrowsersStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsClicksBrowserUsage.get("Days"));
```

List email click platform statistics.

``` java
// stats platform
OutboundClickPlatformStats statsClicksPlatform = client.getOutboundClickPlatformStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsClicksPlatform.getDays());
```

List email click location statistics.

``` java
// stats click location
System.out.println("STATS CLICKS LOCATION");
OutboundClickLocationStats statsClicksLocation = client.getOutboundClickLocationStats(Parameters.init().build("fromDate", lastYear));
System.out.println(statsClicksLocation.getDays());
```