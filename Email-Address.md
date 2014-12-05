### Email address check

Checks for mistyped domains, spaces, atypical characters

Filter by regex
```
^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}$
```
Star rows, then facet by unstarred to see false emails. 


### Search common email domains

In cases where you need to suppress company domain names, make sure to exclude these from the suppression

Filter by regex
```
gmail|yahoo|hotmail|aol|nifty|outlook|orange|facebook|linkedin|ymail|wanadoo.fr|online.fr|mac.com|mail.telepac.pt|mail.bg|msn|vip.163|verizon.net|atmail|bitmessage.ch|fastmail|gmx|hushmail|icloud|lycos|mail.com|mail.ru|rediffmail|runbox|yandex|inbox.com|fanbox
```
filter separately
```
me.com|aim
```

### Search common website domains

- If you're importing into Salesforce using RingLead, note that it may group contacts or leads under the same account by website domain. Avoid merging contacts from different firms by considering shared website domains:

Filter by regex
```
LinkedIn|linkedin|Behance|behance|BDA-Architekten|bda-architekten|NE.jp|ne.jp|Facebook|facebook|Architectes.org|architectes.org|bm-architectes|BM-Architectes|europaconcorsi.com|ec2.it|archilovers.com|world-architects|
```

- Create a second column called "Website 2", and transfer these values over. Delete these addresses from original "Website" column. 
