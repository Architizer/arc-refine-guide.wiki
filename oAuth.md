### **Create new column from OAuth data string:**
### Reference Links:

    [
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_ID at index 11 based on column Provider Info using expression value.parseJson().auth.raw.id",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_ID",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.id",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Nickname at index 11 based on column Provider Info using expression value.parseJson().auth.info.nickname ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Nickname",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.info.nickname ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Gender at index 11 based on column Provider Info using expression value.parseJson().auth.raw.gender ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Gender",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.gender ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Location_ID at index 11 based on column Provider Info using expression value.parseJson().auth.raw.location.id ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Location_ID",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.location.id ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Location_Name at index 11 based on column Provider Info using expression value.parseJson().auth.raw.location.name ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Location_Name",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.location.name ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Locale at index 11 based on column Provider Info using expression value.parseJson().auth.raw.locale ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Locale",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.locale ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Timezone at index 11 based on column Provider Info using expression value.parseJson().auth.raw.timezone ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Username at index 11 based on column Provider Info using expression value.parseJson().auth.raw.username ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Username",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.username ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Link at index 11 based on column Provider Info using expression value.parseJson().auth.raw.link ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Link",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.link ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Employer_ID at index 11 based on column Provider Info using expression value.parseJson().auth.raw.work[0].employer.id ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Employer_ID",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.work[0].employer.id ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Employer_Name at index 11 based on column Provider Info using expression value.parseJson().auth.raw.work[0].employer.name",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Employer_Name",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.work[0].employer.name",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Employer_End_Date at index 11 based on column Provider Info using expression  value.parseJson().auth.raw.work[0].end_date ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Employer_End_Date",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": " value.parseJson().auth.raw.work[0].end_date ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Employer_Start_Date at index 11 based on column Provider Info using expression value.parseJson().auth.raw.work[0].start_date ",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Employer_Start_Date",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.work[0].start_date ",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Signature at index 11 based on column Provider Info using expression value.parseJson().auth.signature",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Signature",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.signature",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Google_ID at index 11 based on column Provider Info using expression value.parseJson().auth.raw.id",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Google_ID",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.id",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Google_Verified at index 12 based on column Provider Info using expression value.parseJson().auth.raw.verified_email",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Google_Verified",
        "columnInsertIndex": 12,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.verified_email",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Google_Link at index 13 based on column Provider Info using expression value.parseJson().auth.raw.link",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Google_Link",
        "columnInsertIndex": 13,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.link",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Google_Gender at index 14 based on column Provider Info using expression value.parseJson().auth.raw.gender",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Google_Gender",
        "columnInsertIndex": 14,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.gender",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Google_Locale at index 15 based on column Provider Info using expression value.parseJson().auth.raw.locale",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Google_Locale",
        "columnInsertIndex": 15,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.locale",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column LinkedIn_ID at index 11 based on column Provider Info using expression value.parseJson().auth.raw.id",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "LinkedIn_ID",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.id",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column LinkedIn_Headline at index 12 based on column Provider Info using expression value.parseJson().auth.raw.headline",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "LinkedIn_Headline",
        "columnInsertIndex": 12,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.headline",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column LinkedIn_Location_Name at index 13 based on column Provider Info using expression value.parseJson().auth.raw.location.name",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "LinkedIn_Location_Name",
        "columnInsertIndex": 13,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.location.name",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column LinkedIn_Location_Country_Code at index 14 based on column Provider Info using expression value.parseJson().auth.raw.location.country.code",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "LinkedIn_Location_Country_Code",
        "columnInsertIndex": 14,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.location.country.code",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column LinkedIn_URL at index 15 based on column Provider Info using expression value.parseJson().auth.raw.public-profile-url",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "LinkedIn_URL",
        "columnInsertIndex": 15,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.public-profile-url",
        "onError": "set-to-blank"
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.toTitlecase()",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.toTitlecase()",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.toTitlecase()",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.toTitlecase()",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Language at index 30 based on column Facebook_Locale using expression grel:value",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "newColumnName": "Facebook_Language",
        "columnInsertIndex": 30,
        "baseColumnName": "Facebook_Locale",
        "expression": "grel:value",
        "onError": "set-to-blank"
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('en_US', 'en_US', 'English (US)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('en_US', 'en_US', 'English (US)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('en_US', 'English (US)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('en_US', 'English (US)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('af_ZA, 'Afrikaans)",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('af_ZA, 'Afrikaans)",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ar_AR, 'Arabic)",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ar_AR, 'Arabic)",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('sq_AL', 'Albanian)",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('sq_AL', 'Albanian)",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ar_AR', 'Arabic)",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ar_AR', 'Arabic)",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ar_AR', 'Arabic')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ar_AR', 'Arabic')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('af_ZA', 'Afrikaans')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('af_ZA', 'Afrikaans')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('af_ZA', 'Afrikaans')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('af_ZA', 'Afrikaans')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('sq_AL', 'Albanian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('sq_AL', 'Albanian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ar_AR', 'Arabic')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ar_AR', 'Arabic')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('hy_AM', 'Armenian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('hy_AM', 'Armenian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('az_AZ', 'Azerbaijani')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('az_AZ', 'Azerbaijani')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('eu_ES', 'Basque')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('eu_ES', 'Basque')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('be_BY', 'Belarusian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('be_BY', 'Belarusian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('bn_IN', 'Bengali')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('bn_IN', 'Bengali')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('bs_BA', 'Bosnian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('bs_BA', 'Bosnian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('bg_BG', 'Bulgarian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('bg_BG', 'Bulgarian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ca_ES', 'Catalan')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ca_ES', 'Catalan')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('cx_PH', 'Cebuano')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('cx_PH', 'Cebuano')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('hr_HR', 'Croatian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('hr_HR', 'Croatian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('cs_CZ', 'Czech')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('cs_CZ', 'Czech')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('da_DK', 'Danish')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('da_DK', 'Danish')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('nl_NL', 'Dutch')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('nl_NL', 'Dutch')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('en_PI', 'English (Pirate)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('en_PI', 'English (Pirate)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('en_GB', 'English (UK)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('en_GB', 'English (UK)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('en_UD', 'English (Upside Down)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('en_UD', 'English (Upside Down)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('en_US', 'English (US)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('en_US', 'English (US)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('eo_EO', 'Esperanto')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('eo_EO', 'Esperanto')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('et_EE', 'Estonian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('et_EE', 'Estonian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('fo_FO', 'Faroese')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('fo_FO', 'Faroese')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('tl_PH', 'Filipino')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('tl_PH', 'Filipino')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('fi_FI', 'Finnish')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('fi_FI', 'Finnish')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('fr_CA', 'French (Canada)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('fr_CA', 'French (Canada)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('fr_FR', 'French (France)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('fr_FR', 'French (France)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('fy_NL', 'Frisian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('fy_NL', 'Frisian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('gl_ES', 'Galician')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('gl_ES', 'Galician')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ka_GE', 'Georgian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ka_GE', 'Georgian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('de_DE', 'German')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('de_DE', 'German')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('el_GR', 'Greek')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('el_GR', 'Greek')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('gn_PY', 'Guarani')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('gn_PY', 'Guarani')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('gu_IN', 'Gujarati')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('gu_IN', 'Gujarati')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('he_IL', 'Hebrew')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('he_IL', 'Hebrew')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('hi_IN', 'Hindi')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('hi_IN', 'Hindi')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('hu_HU', 'Hungarian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('hu_HU', 'Hungarian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('is_IS', 'Icelandic')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('is_IS', 'Icelandic')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('id_ID', 'Indonesian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('id_ID', 'Indonesian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ga_IE', 'Irish')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ga_IE', 'Irish')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('it_IT', 'Italian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('it_IT', 'Italian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ja_KS', 'Japanese (Kansai)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ja_KS', 'Japanese (Kansai)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ja_JP', 'Japanese')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ja_JP', 'Japanese')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('jv_ID', 'Javanese')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('jv_ID', 'Javanese')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('kn_IN', 'Kannada')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('kn_IN', 'Kannada')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('kk_KZ', 'Kazakh')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('kk_KZ', 'Kazakh')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('km_KH', 'Khmer')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('km_KH', 'Khmer')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ko_KR', 'Korean')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ko_KR', 'Korean')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ku_TR', 'Kurdish')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ku_TR', 'Kurdish')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('la_VA', 'Latin')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('la_VA', 'Latin')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('lv_LV', 'Latvian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('lv_LV', 'Latvian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('fb_LT', 'Leet Speak')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('fb_LT', 'Leet Speak')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('lt_LT', 'Lithuanian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('lt_LT', 'Lithuanian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('mk_MK', 'Macedonian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('mk_MK', 'Macedonian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ms_MY', 'Malay')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ms_MY', 'Malay')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ml_IN', 'Malayalam')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ml_IN', 'Malayalam')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('mr_IN', 'Marathi')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('mr_IN', 'Marathi')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('mn_MN', 'Mongolian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('mn_MN', 'Mongolian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ne_NP', 'Nepali')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ne_NP', 'Nepali')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('nb_NO', 'Norwegian (bokmal)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('nb_NO', 'Norwegian (bokmal)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('nn_NO', 'Norwegian (nynorsk)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('nn_NO', 'Norwegian (nynorsk)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ps_AF', 'Pashto')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ps_AF', 'Pashto')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('fa_IR', 'Persian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('fa_IR', 'Persian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('pl_PL', 'Polish')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('pl_PL', 'Polish')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('pt_BR', 'Portuguese (Brazil)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('pt_BR', 'Portuguese (Brazil)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('pt_PT', 'Portuguese (Portugal)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('pt_PT', 'Portuguese (Portugal)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('pa_IN', 'Punjabi')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('pa_IN', 'Punjabi')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ro_RO', 'Romanian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ro_RO', 'Romanian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ru_RU', 'Russian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ru_RU', 'Russian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('sr_RS', 'Serbian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('sr_RS', 'Serbian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('zh_CN', 'Simplified Chinese (China)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('zh_CN', 'Simplified Chinese (China)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('si_LK', 'Sinhala')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('si_LK', 'Sinhala')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('sk_SK', 'Slovak')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('sk_SK', 'Slovak')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('sl_SI', 'Slovenian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('sl_SI', 'Slovenian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('es_ES', 'Spanish (Spain)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('es_ES', 'Spanish (Spain)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('es_LA', 'Spanish')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('es_LA', 'Spanish')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('sw_KE', 'Swahili')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('sw_KE', 'Swahili')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('sv_SE', 'Swedish')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('sv_SE', 'Swedish')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('tg_TJ', 'Tajik')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('tg_TJ', 'Tajik')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ta_IN', 'Tamil')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ta_IN', 'Tamil')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('te_IN', 'Telugu')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('te_IN', 'Telugu')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('th_TH', 'Thai')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('th_TH', 'Thai')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('zh_HK', 'Traditional Chinese (Hong Kong)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('zh_HK', 'Traditional Chinese (Hong Kong)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('zh_TW', 'Traditional Chinese (Taiwan)')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('zh_TW', 'Traditional Chinese (Taiwan)')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('tr_TR', 'Turkish')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('tr_TR', 'Turkish')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('uk_UA', 'Ukrainian')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('uk_UA', 'Ukrainian')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('ur_PK', 'Urdu')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('ur_PK', 'Urdu')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('uz_UZ', 'Uzbek')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('uz_UZ', 'Uzbek')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('vi_VN', 'Vietnamese')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('vi_VN', 'Vietnamese')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Facebook_Language using expression value.replace('cy_GB', 'Welsh')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Facebook_Language",
        "expression": "value.replace('cy_GB', 'Welsh')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('á', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('á', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Á', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Á', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('À', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('À', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('â', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('â', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Â', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Â', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('å', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('å', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Å', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Å', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ä', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ä', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ä', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ä', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ã', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ã', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ã', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ã', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('æ', 'ae')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('æ', 'ae')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Æ', 'AE')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Æ', 'AE')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ç', 'c')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ç', 'c')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ç', 'C')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ç', 'C')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ð', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ð', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ð', 'D')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ð', 'D')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('é', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('é', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('É', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('É', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('è', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('è', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('È', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('È', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ê', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ê', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ê', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ê', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ë', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ë', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ë', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ë', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('í', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('í', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Í', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Í', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ì', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ì', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ì', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ì', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('î', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('î', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Î', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Î', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ï', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ï', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ï', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ï', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ñ', 'n')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ñ', 'n')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ñ', 'N')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ñ', 'N')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ó', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ó', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ó', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ó', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ò', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ò', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ò', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ò', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ô', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ô', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ô', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ô', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ö', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ö', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ö', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ö', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('õ', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('õ', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Õ', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Õ', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ø', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ø', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ø', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ø', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('œ', 'oe')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('œ', 'oe')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Œ', 'OE')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Œ', 'OE')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ú', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ú', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ú', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ú', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ù', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ù', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ù', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ù', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('û', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('û', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Û', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Û', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ü', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ü', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ü', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ü', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ý', 'y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ý', 'y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ý', 'Y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ý', 'Y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ÿ', 'y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ÿ', 'y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('Ÿ', 'Y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('Ÿ', 'Y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('à', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('à', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('ß', 's')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('ß', 's')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('á', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('á', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Á', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Á', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('À', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('À', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('â', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('â', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Â', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Â', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('å', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('å', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Å', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Å', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ä', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ä', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ä', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ä', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ã', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ã', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ã', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ã', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('æ', 'ae')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('æ', 'ae')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Æ', 'AE')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Æ', 'AE')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ç', 'c')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ç', 'c')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ç', 'C')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ç', 'C')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ð', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ð', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ð', 'D')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ð', 'D')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('é', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('é', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('É', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('É', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('è', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('è', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('È', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('È', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ê', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ê', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ê', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ê', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ë', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ë', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ë', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ë', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('í', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('í', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Í', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Í', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ì', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ì', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ì', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ì', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('î', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('î', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Î', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Î', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ï', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ï', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ï', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ï', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ñ', 'n')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ñ', 'n')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ñ', 'N')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ñ', 'N')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ó', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ó', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ó', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ó', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ò', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ò', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ò', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ò', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ô', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ô', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ô', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ô', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ö', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ö', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ö', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ö', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('õ', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('õ', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Õ', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Õ', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ø', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ø', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ø', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ø', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('œ', 'oe')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('œ', 'oe')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Œ', 'OE')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Œ', 'OE')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ú', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ú', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ú', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ú', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ù', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ù', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ù', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ù', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('û', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('û', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Û', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Û', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ü', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ü', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ü', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ü', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ý', 'y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ý', 'y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ý', 'Y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ý', 'Y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ÿ', 'y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ÿ', 'y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('Ÿ', 'Y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('Ÿ', 'Y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('à', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('à', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('ß', 's')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('ß', 's')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('á', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('á', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Á', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Á', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('À', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('À', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('â', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('â', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Â', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Â', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('å', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('å', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Å', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Å', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ä', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ä', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ä', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ä', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ã', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ã', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ã', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ã', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('æ', 'ae')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('æ', 'ae')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Æ', 'AE')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Æ', 'AE')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ç', 'c')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ç', 'c')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ç', 'C')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ç', 'C')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ð', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ð', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ð', 'D')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ð', 'D')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('é', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('é', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('É', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('É', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('è', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('è', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('È', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('È', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ê', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ê', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ê', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ê', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ë', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ë', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ë', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ë', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('í', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('í', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Í', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Í', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ì', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ì', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ì', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ì', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('î', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('î', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Î', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Î', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ï', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ï', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ï', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ï', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ñ', 'n')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ñ', 'n')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ñ', 'N')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ñ', 'N')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ó', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ó', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ó', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ó', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ò', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ò', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ò', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ò', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ô', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ô', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ô', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ô', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ö', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ö', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ö', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ö', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('õ', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('õ', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Õ', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Õ', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ø', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ø', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ø', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ø', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('œ', 'oe')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('œ', 'oe')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Œ', 'OE')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Œ', 'OE')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ú', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ú', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ú', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ú', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ù', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ù', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ù', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ù', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('û', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('û', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Û', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Û', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ü', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ü', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ü', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ü', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ý', 'y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ý', 'y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ý', 'Y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ý', 'Y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ÿ', 'y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ÿ', 'y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('Ÿ', 'Y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('Ÿ', 'Y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('à', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('à', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('ß', 's')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('ß', 's')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column First Name using expression value.replace('?', '')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "First Name",
        "expression": "value.replace('?', '')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Last Name using expression value.replace('?', '')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Last Name",
        "expression": "value.replace('?', '')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Company using expression value.replace('?', '')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Company",
        "expression": "value.replace('?', '')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('á', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('á', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Á', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Á', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('À', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('À', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('â', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('â', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Â', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Â', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('å', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('å', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Å', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Å', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ä', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ä', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ä', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ä', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ã', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ã', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ã', 'A')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ã', 'A')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('æ', 'ae')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('æ', 'ae')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Æ', 'AE')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Æ', 'AE')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ç', 'c')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ç', 'c')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ç', 'C')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ç', 'C')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ð', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ð', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ð', 'D')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ð', 'D')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('é', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('é', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('É', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('É', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('è', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('è', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('È', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('È', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ê', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ê', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ê', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ê', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ë', 'e')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ë', 'e')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ë', 'E')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ë', 'E')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('í', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('í', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Í', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Í', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ì', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ì', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ì', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ì', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('î', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('î', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Î', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Î', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ï', 'i')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ï', 'i')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ï', 'I')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ï', 'I')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ñ', 'n')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ñ', 'n')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ñ', 'N')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ñ', 'N')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ó', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ó', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ó', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ó', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ò', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ò', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ò', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ò', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ô', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ô', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ô', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ô', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ö', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ö', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ö', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ö', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('õ', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('õ', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Õ', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Õ', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ø', 'o')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ø', 'o')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ø', 'O')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ø', 'O')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('œ', 'oe')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('œ', 'oe')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Œ', 'OE')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Œ', 'OE')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ú', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ú', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ú', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ú', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ù', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ù', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ù', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ù', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('û', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('û', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Û', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Û', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ü', 'u')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ü', 'u')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ü', 'U')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ü', 'U')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ý', 'y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ý', 'y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ý', 'Y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ý', 'Y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ÿ', 'y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ÿ', 'y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('Ÿ', 'Y')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('Ÿ', 'Y')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('à', 'a')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('à', 'a')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('ß', 's')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('ß', 's')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/text-transform",
        "description": "Text transform on cells in column Job Title using expression value.replace('?', '')",
        "engineConfig": {
            "facets": [],
            "mode": "row-based"
        },
        "columnName": "Job Title",
        "expression": "value.replace('?', '')",
        "onError": "keep-original",
        "repeat": false,
        "repeatCount": 10
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Employer_Work_Position at index 11 based on column Provider Info using expression value.parseJson().auth.raw.work[0].position",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Employer_Work_Position",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.work[0].position",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column Facebook_Employer_Work_Position at index 11 based on column Provider Info using expression value.parseJson().auth.raw.work[0].position.name",
        "engineConfig": {
            "facets": [
                {
                    "invert": false,
                    "expression": "row.flagged",
                    "selectError": false,
                    "omitError": false,
                    "selectBlank": false,
                    "name": "Flagged Rows",
                    "omitBlank": false,
                    "columnName": "",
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
        "newColumnName": "Facebook_Employer_Work_Position",
        "columnInsertIndex": 11,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.raw.work[0].position.name",
        "onError": "set-to-blank"
    },
    {
        "op": "core/column-addition",
        "description": "Create column LinkedIn_Public_Profile_URL2 at index 15 based on column Provider Info using expression value.parseJson().auth.info.urls.linkedin",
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
        "newColumnName": "LinkedIn_Public_Profile_URL2",
        "columnInsertIndex": 15,
        "baseColumnName": "Provider Info",
        "expression": "value.parseJson().auth.info.urls.linkedin",
        "onError": "set-to-blank"
    }
]


Google Language Codes:  
https://developers.google.com/adwords/api/docs/appendix/languagecodes  

LinkedIn Country Codes:  
http://booleanstrings.com/2012/11/15/100-country-codes-on-linkedin/
