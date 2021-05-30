


# IMPORTANT
All field syncs follow the route

App A >> SF >> App B

In other words, 2 Apps won't be synchronizing data between themselves. Any sync MUST involve App A pushing the data to Salesforce and pulling it from it towards App B. 


# Salesforce

## Accounts

### Segments

## Contacts

### Time Zones

Time Zones
Source: https://msdn.microsoft.com/en-us/library/ms912391(v=winembedded.11).aspx
Customization:
* Joined fields
* Added GMT >> UTC/GMT

Time Zone Area


### Segments


# Encharge

Custom fields are organized in Folders whose name corresponds to TIOF project codes.
[TIOF]
[TIOF TU]
etc.

Inside each Folder are stored the corresponding Project's Custom Fields.

Custom fields take the sane name as in Salesforce.


## Segments


## Field correspondance

| Salesforce | Encharge.io | Notes |
|--|--|--|
| Email | email | |
| ??? | firstName | |
| ??? | lastName | |
| Name | name | |
| npsp__Primary_Affiliation__c | company |  |
| TIOF_Website__c | website | |
| ??? | salutation | |
| Title | title | |
| ??? | leadScore | |
| ??? | userId | |
| ??? | updatedAt | |
| HasOptedOutOfEmail | unsubscribed | |
| ??? | id | |
| ??? | enchargeAnonymousId | |
| ??? | segmentAnonymousId | |
| ~~Phone~~ | phone | Do NOT sync |
| ~~MailingAddress~~ | address | Do NOT sync |
| ??? | country | |
| ??? | city | |
| ??? | state | |
| ~~???~~ | postcode | Do NOT sync |
| TIOF_Time_Zone__c | timezone | |
| ??? | groupId | |
| ??? | referrer | |
| ??? | firstReferrer | |
| ??? | UTMSource | |
| ??? | UTMMedium | |
| ??? | UTMTerm | |
| ??? | UTMContent | |
| ??? | UTMCampaign | |
| ??? | firstUTMSource | |
| ??? | firstUTMMedium | |
| ??? | firstUTMTerm | |
| ??? | firstUTMContent | |
| ??? | firstUTMCampaign | |
| ??? | landingPage | |
| N/A | ip | Do NOT sync |
| N/A | platform | Do NOT sync |
| N/A | browser | Do NOT sync |
| N/A | deviceType | Do NOT sync |
| N/A | device | Do NOT sync |
| PENDING | unsubscribeReason | |
| ??? | MRR | |
| ??? | trialStart | |
| ??? | trialEnd | |
| ??? | deletedAt | |
| ??? | validationResult | |
| ??? | validationConfidence | |
| ??? | isEmailDisposable | |
| ??? | isEmailRole | |
| N/A | TIOF_Sync_Status | This is an internal indicator for Encharge |
| LeadSource | LeadSource | x |
| ??? | Rolling | |
| Title | Title | |
| N/A | Airmeet_Registration | To be updated to: TIOF_Airmeet_Registration / To be deprecated and introduced in LeadSource |
| TIOF_Segment_TU_Open_Source_Project__c | TIOF_Segment_TU_Open_Source_Project__c | |
| TIOF_Segment_TU_Organization__c | Segment_Organization | To be updated to: TIOF_Segment_TU_Organization__c |
| TIOF_Segment_TU_Speaker__c | Segment_Speaker | To be updated to: TIOF_Segment_TU_Speaker__c |
| TIOF_Segment_TU_Audience__c | Segment_Audience | To be updated to: TIOF_Segment_TU_Audience__c |
| TIOF_Segment_TIOF_Newsletter__c | Segment_Newsletter | To be updated to: TIOF_Segment_TIOF_Newsletter__c |
| TIOF_Time_Zone_Area__c | TIOF_Time_Zone_Area__c | |
|  |  | |





