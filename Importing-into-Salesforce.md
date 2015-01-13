
## Use Cases for RingLead

### Importing new leads or contacts
- Import a tab \t separated file with UTF-16 encoding. You can export a \t file in google refine using the Custom Tabular Exporter. 
- When upserting records, you can adjust how Ringlead matches on the Account Name and other fields under Account Name.
```
    Loose - match by similar company name, phone, website and more
    Medium - match by similar company name field only
    Strong - match by exact company name field Address fields are always considered when looking at duplicate  Accounts. To require portions of the address, you may select that option from the appropriate dropdown. 
    Considered - Considered to match existing Accounts Required - Required to match existing Accounts
```

##### Note on common website domains
- If you're importing into Salesforce using RingLead, note that it may group contacts or leads under the same account by website domain. Avoid merging contacts from different firms by considering shared website domains:

In google refine, filter by regex

`LinkedIn|linkedin|Behance|behance|BDA-Architekten|bda-architekten|NE.jp|ne.jp|Facebook|facebook|Architectes.org|architectes.org|bm-architectes|BM-   Architectes|europaconcorsi.com|ec2.it|archilovers.com|world-architects|archinet|architectsusa.com|members.architecture.com|picasaweb.google.com|web.mac.com|enablis.co.uk|host.trustab.org|sites.google.com|www.firmy.cz`

- Create a second column called "Website 2", and transfer these values over. Delete these addresses from original "Website" column. 

### Data cleaning
- Merging leads, contacts, or accounts



## Use Cases for Import Wizard 

###Updating records
- Go to Data Management | Import Leads | Start the Import Wizard
- Under Matching Type, choose Salesforce.com ID
- Select Overwrite existing lead values
- Map the Lead ID / Contact ID field to the Lead ID / Contact ID column in your local file
- Map other fields, review, and import (Note: MUST have Last Name to update / import records)
- More info [here](https://help.salesforce.com/HTViewHelpDoc?id=faq_import_general_update_with_import_wizard.htm&language=en_US)


##Use Cases for [dataloader.io](www.dataloader.io)

###Replacing values with nulls
Note it is not possible to update a field with a blank value using the Import Wizard. It can be done with Data Loader, but this will only run on Windows. Instead, login to dataloader.io
- Select NEW TASK > Import
- Click 'Update' if you're only replacing existing fields. 'Upsert' if you're both replacing and adding new records.
- Select the object you're updating (e.g. Contact)
- Under advanced [settings](https://help.salesforce.com/apex/HTViewSolution?id=000005442&language=en_US) check "Insert Null Values"

###Deleting records
- Selected NEW TASK > Delete
- Select your connection and object
- Select your ID field
- More info [here](https://dataloader.io/deleting-data-salesforce). 