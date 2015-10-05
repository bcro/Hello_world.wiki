# Animal Group Membership Service Boundary
> All traits that describe the group membership of an individual animal be stored and delivered to authorised requestors

Business Owner: **Eileen Healey** (Farm Systems Support Manager)<br>
<br>
Supported by: **Team Trident** _techdevteam3@lic.co.nz_

####**Contents**<br>
1. [Key Contacts](/lic-nz/sb-AnimalGroupMembership/wiki#key-contacts) <br>
2. [Concepts](/lic-nz/sb-AnimalGroupMembership/wiki#concepts) <br>
3. [End points](/lic-nz/sb-AnimalGroupMembership/wiki#end-points) <br>
4. [Dependencies](/lic-nz/sb-AnimalGroupMembership/wiki#dependencies) <br>
5. [Events & Messaging](/lic-nz/sb-AnimalGroupMembership/wiki#events-and-messaging) <br>
6. [Verifiers & Parsers](/lic-nz/sb-AnimalGroupMembership/wiki#verifiers-and-parsers) <br>
7. [Architecture](/lic-nz/sb-AnimalGroupMembership/wiki#architecture) <br>
8. [Data](/lic-nz/sb-AnimalGroupMembership/wiki#data) <br>
9. [Requirements](/lic-nz/sb-AnimalGroupMembership/wiki#requirements) <br>
<br>

## Key contacts
> These are the best people to get in touch with if you have questions about the Animal Group Membership service boundary or it's primary consumers.<br>

####**Business Contacts**
**Business Owner** <br>
Eileen Healey(Farm Systems Support Manager)  _ehealey@lic.co.nz_ <br>
**Data Expert**<br>
Amanda Anderton (Senior Business Analyst)  _aanderton@lic.co.nz_ <br>

####**Technology Contacts**<br>
Sam Edwards (Business Analyst, Team Delta) Web development team  _sedwards@lic.co.nz_ <br>
Nick Winter (Service Delivery Manager) Trident, Poseidon & Sizzle development teams  _nwinter@lic.co.nz_ <br>
<br>
## Concepts
> Key business and technical concepts that are important to an Animal Group Membership.
<br>

####**Animals in herd**<br>
_List of all the animals current in a herd, with a herd being defined by animal group bp number_
<br>
####**Management number**<br>
_An animal can be assigned a management number at anytime it is within a herd and is not mandatory. The management number is unique within a herd and an animal may have a number of management numbers in its lifetime._
_Additional information captured with the management number is the start and end dates for the time that animal is part of the herd._
<br>
####**Animal in herd on date**<br>
_On any date in the past "Animal in herd on date" will return a list of animals which were in that herd on any specific date._
<br>
####**Animals in herd between dates**<br>
_Concept to identify membership of a herd between dates, "Animals in herd between dates" will return a list of animals which were in that herd between the date specified date. If an animal has left and returned to a herd within the requested time frame it will be included twice within the result list_

####**Minda event validation**<br>
_This is responsible for the validation of an animals membership within a herd on a specific date that an event occurred._

####**Minda event purchase by EID**<br>
_It is responsible for the MINDA event purchase of an animal by EID._
<br>

## End Points
> Information pertaining to how to get data in or out of the Animal Group Membership service boundary

### Web APIs

Allows an external consumer (Protrack Shed, or other authorised application) to obtain Animal Group Membership owned <a name="pookie"></a> data for a particular animal. The requesting consumer must be granted access to the particular animal in order to retrieve data.

#####**More Info**
[API Test Harness & Documentation](http://itops-test.api.minda.livestock.org.nz/services/animalgroupmembership/)<br>
Source<br>
Unit tests<br>

### Plugins
Allows another service boundary consumer (internal to LIC) to obtain Animal Group Membership owned data for a particular animal. The requesting consumer must be granted access to the particular animal or its current herd in order retrieve data.

#####**More Info**
[Plugin Test Harness & Documentation](http://itops-test.api.minda.livestock.org.nz/Plugins)
<br>

## Dependencies
> Other service boundaries that deliver key fundamental functions for the consumers of Animal Group Membership related things.

### Animal Group Membership depends on
Service Boundary | Component | Notes
-----------------|-----------|---
Animal Group Identity | GroupIdentifiersMap | Getting Region and Herd code for a herd given its AnimalGroupBPNumber
Animal Identity | IdentityComponent | <a name="amimal"></a>Getting AnimalGroupBPNumber for an animal based on AnimalKey. Getting animal identity information for UI display purposes (EID, BirthID, Management Number)
MINDA Web | Core, and Assets |

### Depending on Animal Group Membership
Service Boundary | Component | Notes
-----------------|-----------|-------
Protrack 2G | Get Data Methods| Shed requests updates to an animals Animal Group Membership data on initial load or after a Herd Test
MINDA Lookup App | <a name="animal2"></a>Get Data Methods| ITOps.Mobile requests an animals Animal Group Membership to upload to the Lookup App on request
All MINDA Events [EPS] (https://github.com/lic-nz/sb-EventProcessing/wiki) |  All events validated to determine that the animal was in the herd on the date of the event. On membership change this event will trigger the re-validation of any events pending in the Holding Pen for an animal
ITops Herd Testing | Web API Get method | Uses FindAnimalKeysInAnimalGroup method
<br>


## Events and Messaging
> List of events and messages issued within Animal Group Membership service boundary.<br>
> Animal Group Membership publishes these events for other Service Boundaries to listen to.<br>
> Contracts available in `LIC.Services.AnimalGroupMembership.Events` nuget package.<br> 

#### IAnimalManagementNumberModified
_Published every time an animals management number identifier is changed in DB2. Event sends_ **MapReference**, **HerdNumber**, **AnimalKey**.

#### IHerdMembershipModified
_Published every time an animals herd membership is changed in DB2. Event sends_ **MapReference**, **HerdNumber**, **AnimalKey**.

<br>

## Verifiers and Parsers
> verifier and parser routines provided by Animal Group Membership.<br>

#### Verify a tag is in use in a herd on a date
_Pass in a tag number, date and animal group BP number. This will verify whether that tag number was allocated to a current animal in the herd on that date._<br>

## Architecture
> Some helpful diagrams to explain how various moving parts of this service boundary interact.<br>

Diagram      | Description 
------------ | ------------ 
[Animal Group Membership Logical] (https://docs.google.com/document/d/14CUp8YB9WzuhQBFIXv6dQAZp4Zku9FdW6VCGK_NHUBA)| Logical connections between key entities

<br>

## Data
> Entity diagrams to help understand how the key concepts are stored and relate to each other within the MINDA On The Web database.<br>

Item | Description 
---- | ------------ 
[Purchase by EID](https://docs.google.com/document/d/1p575gx7Qg14B7i0SjbYFWGr3hDT-DVCPnDxLQXOczik)|MINDA On The Web tables involved in processing a purchase by EID event
<br>

## Requirements
> Derived with subject matter and technical experts to provide feasibility prior to feature development.

### Business Rules

[Validation rules extracted from code] (http://itops-dev.api.minda.livestock.org.nz/validationrules/animalgroupmembership)

| Rule | Context | Type |  
|------|---------|------| 
| Cow must be current in the herd on the <event> date | Cow must be alive and located in this customer's herd to record this event. <br>**Message:** The animal was not in the herd on this date. | Error | 
| Cow must still be in the herd | Cow must be alive and still located in this customer's herd (e.g. not sold on to another herd). <br>**Message:** The animal is now in a different herd. | Error | 
| Warn if cow is no longer current | Cow is not located in any herd (has died or been culled). <br>**Warning:** The animal is no longer in the herd. | Warning | 


### Acceptance Criteria
_Acceptance criteria documents phrase the requirements - describe the behaviour of a feature or change (what you will observe when the story is successfully complete).<br>
Contains test scenarios that describe how to prove the feature is working as expected on completion._<br>

Item | Description 
---- | ------------ 
[Animal Group Membership docs](https://drive.google.com/?authuser=0&urp=https://github.com/lic-nz/sb-AnimalGroupMembership#folders/0B5lxDw8FhpC-T3BGazBIRGhGRjQ)|Documents that define the change notification processes, web API and get data methods |