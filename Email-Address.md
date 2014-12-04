### Email address check

Checks for mistyped domains, spaces, atypical characters

Filter by regex
```
^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}$
```
Star rows, then facet by unstarred to see false emails. 


### Search common email domains

Filter by regex
```
gmail|yahoo|hotmail|aol|aim|nifty|outlook|orange|facebook|linkedin|ymail|wanadoo.fr|online.fr|mac.com|mail.telepac.pt|mail.bg|msn.com|vip.163|verizon.net|atmail|bitmessage.ch|fastmail|gmx.com|hushmail|icloud|lycos|mail.com|mail.ru|rediffmail|runbox|
```
filter separately
```
me.com
```

### Search common website domains

- If you're importing into Salesforce using RingLead, note that it may group contacts or leads under the same account by website domain. Avoid merging contacts from different firms by considering shared website domains:

Filter by regex
```
LinkedIn|linkedin|Behance|behance|BDA-Architekten|bda-architekten|NE.jp|ne.jp|Facebook|facebook|Architectes.org|architectes.org|bm-architectes|BM-Architectes|europaconcorsi.com|ec2.it|archilovers.com|world-architects|
```

- Create a second column called "Website 2", and transfer these values over. Delete these addresses from original "Website" column. 
