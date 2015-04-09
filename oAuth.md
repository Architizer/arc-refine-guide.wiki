### **Create new column from OAuth data string:**

    {
    "op": "core/column-addition",
    "description": "Create column Facebook_Timezone at index 11 based on column Provider Info using expression value.parseJson().auth.raw.timezone ",
    "engineConfig": {
      "facets": [
        {
          "expression": "row.flagged",
          "invert": false,
          "selectError": false,
          "omitError": false,
          "name": "Flagged Rows",
          "selectBlank": false,
          "columnName": "",
          "omitBlank": false,
          "type": "list",
          "selection": [
            {
              "v": {
                "v": true,
                "l": "true"
              }
            }
          ]
        }
      ],
      "mode": "row-based"
    },
    "newColumnName": "Facebook_Timezone",
    "columnInsertIndex": 11,
    "baseColumnName": "Provider Info",
    "expression": "value.parseJson().auth.raw.timezone ",
    "onError": "set-to-blank"}

### Reference Links:
Google Language Codes:  
https://developers.google.com/adwords/api/docs/appendix/languagecodes  

LinkedIn Country Codes:  
http://booleanstrings.com/2012/11/15/100-country-codes-on-linkedin/
