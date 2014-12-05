
## Use Cases for RingLead

#### >Importing new leads or contacts

#### >Data Cleanse


##### Note: Common website domains

- If you're importing into Salesforce using RingLead, note that it may group contacts or leads under the same account by website domain. Avoid merging contacts from different firms by considering shared website domains:

Filter by regex
```
LinkedIn|linkedin|Behance|behance|BDA-Architekten|bda-architekten|NE.jp|ne.jp|Facebook|facebook|Architectes.org|architectes.org|bm-architectes|BM-Architectes|europaconcorsi.com|ec2.it|archilovers.com|world-architects|
```

- Create a second column called "Website 2", and transfer these values over. Delete these addresses from original "Website" column. 

## Use Cases for Import Wizard 

###Updating records
- Go to Data Management | Import Leads | Start the Import Wizard
- Under Matching Type, choose Salesforce.com ID
- Select Overwrite existing lead values
- Map the Lead ID / Contact ID field to the Lead ID / Contact ID column in your local file
- Map other fields, review, and import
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