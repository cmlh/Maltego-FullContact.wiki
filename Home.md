# Maltego integrated with @FullContact
## @FullContact Use Cases
1. [Profile Enrichment](https://www.fullcontact.com/what-we-do/profile-enrichment/)
1. [Identity Resolution](https://www.fullcontact.com/what-we-do/identity-resolution/)
1. [Fraud Prevention](https://www.fullcontact.com/what-we-do/fraud-prevention/)
## Supported API Endpoints
### API v2
All @FullContact API v2 endpoints are supported that integrate with [Maltego] entities and includes the following:
1. [Person](https://www.fullcontact.com/developer/docs/person/)
1. [Company](https://www.fullcontact.com/developer/docs/company/)
1. [E-mail Verification](https://www.fullcontact.com/developer/docs/email-verification)
1. [Name](https://www.fullcontact.com/developer/docs/name/)
1. [Location](https://www.fullcontact.com/developer/docs/location/)
1. [Account Stats](https://www.fullcontact.com/developer/docs/account-stats/)

Both the [Name](https://www.fullcontact.com/developer/docs/name/) and [Location](https://www.fullcontact.com/developer/docs/location/) API v2 endpoints are no longer listed on the [FullContact Developer API Documentation](https://www.fullcontact.com/developer/docs/) web page.

All @FullContact APIv2 endpoints are subject to the [FullContact Services Agreement](https://www.fullcontact.com/services-agreement/)

# Maltego
## Installation

The **Maltego Transform Hub is the preferred installation method** for end users with Maltego clients from [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html) and onwards, i.e. v4.1 "m4", "CE" (Community Edition), "Classic" and "XL".

End users with Maltego clients prior to the [v3.6 "Chlorine" release](http://maltego.blogspot.com.au/2015/02/calling-all-transform-writers-and.html), i.e. v3.3 "Radium", v3.4 "Tungsten" and v.3.5 "Carbon" are **no longer supported** due to the rotation of the X.509 Certificate in these versions [of the Maltego clients].
 
### Maltego Transform Hub
The @FullContact Maltego integration can be installed with the Maltego Transform Hub by dragging the mouse over and then clicking the _"Install"_ button as per the following screenshot of the Maltego Client User Interface (UI):

![m4 Transform Hub](https://github.com/cmlh/Maltego-FullContact/raw/gh-pages/images/Transform_Hub.png)

#### Maltego Transform Setting

##### FullContact API Key

###### Upon Installation
A ["Free"](https://dashboard.fullcontact.com/register) or ["Paid"](https://www.fullcontact.com/developer/pricing/) @FullContact API Key is obtained during sign up to the @FullContact [Developer Dashboard](https://dashboard.fullcontact.com/register)

The @FullContact API Key is then entered into respective field of the Maltego "_FullContact_" dialog box:

![m4 Transform Setting](https://raw.githubusercontent.com/cmlh/Maltego-FullContact/gh-pages/images/Transform_Setting-API_Key.PNG)

###### Replace FullContact API Key
1. You can also generate a new @FullContact API Key by clicking "_Generate New API Key_" button after authenticating to the [@FullContact Dashboard](https://dashboard.fullcontact.com/add-key) as shown in the screenshot below:

![@FullContact Dashboard "Your API Keys"](https://raw.githubusercontent.com/cmlh/Maltego-FullContact/gh-pages/images/Generate_FullContact_API_Key.PNG)

1. Click _Details_ on _Home_->_Transform Hub_->_FullContact_

![Transform Hub](https://github.com/cmlh/Maltego-FullContact/raw/gh-pages/images/Transform_Hub-Settings.png)

1. Click _Settings_

![Transform Seed Details](https://github.com/cmlh/Maltego-FullContact/raw/gh-pages/images/Transform_Seed_Details-Settings.PNG)

1. Enter the replacement @FullContact API Key into the _Transform Seed Settings_

![Transform Seed Settings](https://github.com/cmlh/Maltego-FullContact/blob/gh-pages/images/Transform_Seed_Settings.PNG)

### Maltego Configuration File
The Maltego Configuration File is available on GitHub as [`Maltego-Configuration-FullContact.mtz`](https://raw.githubusercontent.com/cmlh/Maltego-FullContact/master/Maltego-Configuration-FullContact.mtz)

You do not need to import the [Maltego Configuration File](https://raw.githubusercontent.com/cmlh/Maltego-FullContact/master/Maltego-Configuration-FullContact.mtz) if you have already installed the [`CaseFile Entities`](https://paterva.com/web7/about/hub.php#community)

## Maltego Configuration
### Maltego Entities
#### [CaseFile Entities](https://paterva.com/web7/about/hub.php#community)
The following `CaseFile Entities` from the [Transform Hub](https://paterva.com/web7/about/hub.php#community) are supported:
 - `maltego.company` for [Lookup by Company Name](https://www.fullcontact.com/developer/docs/company/#lookup-by-company-name)
- `maltego.Male` for [Name Stats](https://www.fullcontact.com/developer/docs/name/#name-stats)
- `maltego.Female`for [Name Stats](https://www.fullcontact.com/developer/docs/name/#name-stats)
#### Custom Entities
~The "_Location Expanded_" `fullcontact.Location` entity is added to support the Continent, State, [State] Code and County not available in the `maltego.Location` entity which it is inherited from.~

The "_Link Analysis_" `cmlh.Node` entity is added to support the `Deliverable`, `Catchall`, `Disposable` et al flags of the [E-mail Verification API v2](https://www.fullcontact.com/developer/docs/email-verification/#email-verification-overview) .
### Maltego Transforms
All @FullContact APIv2 endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_E-mail Address_" `maltego.EmailAddress` To [`E-mail Verification`](https://www.fullcontact.com/developer/docs/email-verification)

#### Person
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Person`](https://www.fullcontact.com/developer/docs/person/)
1. From "_Hash_" `maltego.Hash` To [`Person`](https://www.fullcontact.com/developer/docs/person/)
1. From "_Telephone_" to [`Person`](https://www.fullcontact.com/developer/docs/person/#lookup-by-phone)
1. From "_Twitter_" to ['Person'](https://www.fullcontact.com/developer/docs/person/#lookup-by-twitter)

#### Name
1. From "_Phrase_" `maltego.Phrase` To [`Name Normalizer`](https://www.fullcontact.com/developer/docs/name/#name-normalization)
1. From "_Alias_" `maltego.Alias` To [`Name Deducer`](https://www.fullcontact.com/developer/docs/name/#name-deducer)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Name Deducer`](https://www.fullcontact.com/developer/docs/name/#name-deducer)
1. From "_Person_" `maltego.Person` To [`Name Parser`](https://www.fullcontact.com/developer/docs/name/#name-parser)
1. From "_Person_" `maltego.Person` To [`Name Stats`](https://www.fullcontact.com/developer/docs/name/#name-stats)

#### Company
1. From "_Domain_" `maltego.Domain` To [`Company Lookup`](https://www.fullcontact.com/developer/docs/company/#lookup-by-domain)
1. From "_Company_" `maltego.Company` To [`Company Lookup`](https://www.fullcontact.com/developer/docs/company/#lookup-by-company-name)

#### Location
1. From "_Phrase_" `maltego.Phrase` To [`Location Normalizer`](https://www.fullcontact.com/developer/docs/location/#location-normalization)
1. From "_Location_" `maltego.Location` To [`Location Enrichment`](https://www.fullcontact.com/developer/docs/location/#location-enrichment)

#### Account Statistics
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Account Stats`](https://www.fullcontact.com/developer/docs/account-stats/)
1. From "_Location_" `maltego.Location` To [`Account Stats`](https://www.fullcontact.com/developer/docs/account-stats/) 
1. From "_Domain_" `maltego.Domain` To [`Account Stats`](https://www.fullcontact.com/developer/docs/account-stats/)
1. From "_Person_" `maltego.Person` To [`Account Stats`](https://www.fullcontact.com/developer/docs/account-stats/)
1. From "_Phrase_" `maltego.Phrase` To [`Account Stats`](https://www.fullcontact.com/developer/docs/account-stats/)

#### Disclaimer
`Subject to https://www.fullcontact.com/services-agreement/    Contact: christian.heinrich@cmlh.id.au`

### Maltego Machines
There are two Maltego Machines labelled `FullContact`.

### Maltego User Interface (UI) Messages

#### "Location" Maltego Transform

_"Normalized Location: [String]"_

## Recommended Workflow
The `FullContact` [Maltego Machines](https://github.com/cmlh/Maltego-FullContact/wiki/Maltego-Integration#maltego-machines) follow these workflows.
### @FullContact Location API v2
1. Select "_Phrase_" `maltego.Phrase` Maltego Entities and execute the `Location Normalizer` Maltego Transform.
1. Select "_Location_" `maltego.Location` Maltego Entities and execute the `Location Enrichment` Maltego Transform.
### @FullContact Name API v2
1. Select "_Phrase_" `maltego.Phrase` Maltego Entities and execute the `Name Normalizer` Maltego Transform.
1. Select "_Alias_" `maltego.Alias` Maltego Entities and execute the `Name Deducer` Maltego Transform.
1. Select "_Person_" `maltego.Person` Maltego Entities and execute the `Name Stats` Maltego Transform.

## Uptime Status
The uptime status web page has been published at https://stats.uptimerobot.com/RP8m3CJKL