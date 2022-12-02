
# Dorking 
## Introduction: 
Johnny Long is considered to be one of the first pioneers to exploit the google search engine. In 2002, he started to use google dork queries in order to find hidden files on unsecure websites. Also known as a dork, it’s a custom query that utilizes a string of advanced search operators to find certain information on google.

```
e.g.

Some common advanced google search operators: 

"filetype:" Put the desired file type after "filetype:" to search the web for any pages with that specific filetype.
  
"inurl:" Put the desired topic you are interested in after "inurl:", and any websites with that specific topic in the URL will come up. 

"intext:" Put the desired word(s) you are searching for after "intext:", and any websites that have those word(s) anywhere on the page will result. 
```
Google’s incredible web crawler enables dorking. A web crawler, also known as a "bot", is a program that is made with the intention of browsing the internet. Every web browser has one, but they are not all made the same. By dorking, information can be found on web pages that wouldn’t normally be seen with basic queries. Some of this information includes the following: 

* Usernames and passwords 
* Email address lists
* Sensitive documents
* Personally identifiable information
* Personally identifiable financial information
* Website vulnerabilities

In the wrong hands, this information can cause serious harm for websites that are not properly setup. 
## Dangers:
Hackers use this information for different illegal activities including selling the info to other criminals for money. In order to deny access to a web crawler's suspicious requests, the robots.txt file has to be configured properly. The problem is, it can very time consuming for a small company/hobbyist to learn how to configure it in the correct format. 
```
e.g.

In your robots.txt file for your website, type this to block reputable web crawlers from accessing a sensitive/important image.

User-agent: Googlebot
Disallow: /images/"nameofimage"."imagefiletype" 
```
Use [Google's informative article](https://developers.google.com/search/docs/crawling-indexing/robots/intro) to further help setup your robots.txt file configuration.




Although, there are some web crawler bots that will completely ignore these robots.txt commands. Web crawlers that are used for malicious intent can be referred to as "malicious bots" or "bad bots". It is usually intentional if someone is utilizing a web crawler that doesn't comply with the robots.txt file for dorking purposes.

***
  
### Malicious bots:
The following web crawlers are considered to be malicious bots:  

* DotBot
* SEMrushBot 
* AhrefsBot 
* Majestic 
* PetalBot

These malicious bots can access the following information if you don't have a firewall on your website:

* Metadata: 

If a hacker gains access to your pictures, they will most likely look into the metadata attached to it. Metadata data can expose a lot of personal information including your name, contact information, and possibly the location of where the picture was taken. If you want to learn more about the metadata in pictures and how to remove it, use this [article](https://expertphotography.com/metadata-exif-iptc-xmp/) for help. Be sure that you’ve removed any metadata in pictures before uploading them to your website.

* Usernames and passwords:

Usernames and passwords can be sold on the dark web, and can be used for other malicious intent. 

* Email lists from excel sheets:

Massive email lists can be found easily. Email spammers can use these excel files to grow their arsenal for [phishing attacks](https://www.imperva.com/learn/application-security/phishing-attack-scam/). They could also sell email lists on the [dark web](https://www.csoonline.com/article/3249765/what-is-the-dark-web-how-to-access-it-and-what-youll-find.html).

***

### Preventions:
Since malicious bots can go straight through the robots.txt file, you should always password-protect any files you want hidden from the rest of the internet. If you don't have a web application firewall (WAF) on your website, then malicious bots can access it without contest, and access any sensitive information that is "hidden". A WAF acts as a filter for incoming web traffic on a website. So when the WAF detects a malicious bot or an attack, it denies its access to the website. You can also whitelist any known malicious web crawlers from indexing your website. Although a WAF offers protection from most malicious bots, it won't be able to stop all of them. This is why you should have multiple security layers, and a professional security consultant to analyze web traffic on your website.

## Conclusion:
Web crawlers have been around since 1994, beginning with the original [WebCrawler](http://www.thinkpink.com/bp/WebCrawler/WWW94.html). It started off innocently as a way to efficiently browse the web, but as time went on, internet users found a way to utilize web crawlers as a way to perform malicious activities. Currently, there has been a significant rise in malicious bot attacks on E-commerce. A 106% rise of bot attacks in the past year shows how important it is to spread awareness of malicious bots and what they do. These bots can steal credit card information and log in credentials from databases on E-commerce sites. It has become increasingly important in today's day of age to secure any potential vulnerabilities on your website. This includes using a WAF, properly configuring your robots.txt file, password-protecting your files, adding CAPTCHAs, and hiring a security consultant if it comes down to it.

## References: 
Awati, R., &amp; Wigmore, I. (2022, September 23). What is a google dork query and how to protect yourself? WhatIs.com. Retrieved December 2, 2022, from https://www.techtarget.com/whatis/definition/Google-dork-query 

Eaton, B. (2022, August 19). Web crawlers - top 10 most popular. KeyCDN. Retrieved December 2, 2022, from https://www.keycdn.com/blog/web-crawlers 

Google. (2022, November 22). Introduction to robots.txt. Google. Retrieved December 2, 2022, from https://developers.google.com/search/docs/crawling-indexing/robots/intro 

Google. (2022, September 16). Remove images hosted on your site from search results. Google. Retrieved December 2, 2022, from https://developers.google.com/search/docs/crawling-indexing/prevent-images-on-your-page 

Guccione, D. (2021, July 1). What is the dark web? how to access it and what you'll find. CSO Online. Retrieved December 2, 2022, from https://www.csoonline.com/article/3249765/what-is-the-dark-web-how-to-access-it-and-what-youll-find.html 

Harnish, B. (2022, January 28). An seo guide to google advanced search operators. Search Engine Journal. Retrieved December 2, 2022, from https://www.searchenginejournal.com/google-search-operators-commands/215331/#close 

Kusters, R. (2022, May 10). How to tackle Bad Bots in online retail. Spiceworks. Retrieved December 2, 2022, from https://www.spiceworks.com/it-security/vulnerability-management/guest-article/how-to-tackle-bad-bots-in-online-retail/ 

Long, J. (n.d.). Welcome to the Google Hacking Database (GHDB)! Google hacking database. Retrieved December 2, 2022, from https://web.archive.org/web/20070301193840/http://johnny.ihackstuff.com/ghdb.php 

RoddyT3ch. (2022, January 12). Advanced searching with google dorking. Medium. Retrieved December 2, 2022, from https://systemweakness.com/advanced-searching-with-google-dorking-ca2a34f975f3  