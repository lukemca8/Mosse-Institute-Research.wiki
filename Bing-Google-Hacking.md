### IN PROGRESS...
# Google and Bing Dorking 
## Introduction 
Johnny Long is considered to be one of the first pioneers to exploit the google search engine. In 2002, he started to use google dork queries in order to find hidden files on unsecure websites. Also known as a dork, it’s a custom query that utilizes the advanced search operators to the searcher’s advantage. Google’s incredible search engine enables dorking. By dorking, information can be found on web pages that wouldn’t normally be seen with basic queries. Some of this information includes the following: 

* Usernames and passwords 
* Email address lists
* Sensitive documents
* Personally identifiable information
* Personally identifiable financial information
* Website vulnerabilities

In the wrong hands, this information can cause serious harm 
## Dangers
Hackers use this information for different illegal activities including selling the info to other criminals for money. In order to deny access to a web crawler's suspicious requests, the robots.txt file has to be configured properly.

```

e.g.

In your robots.txt file for your website, type this to block reputable web crawlers from accessing sensitive/important images.

User-agent: Googlebot-Image
Disallow:  /images/"nameofimage"."imagefiletype" 

```
Although, there are some web crawler bots that will completely ignore these robots.txt commands. Web crawlers that are used for malicious intent can be referred to as "Bad bots". It is usually intentional if someone is utilizing a web crawler that doesn't comply with the robots.txt file for dorking purposes.  
### Bad bots
The following 
