# Maltego integrated with @FullContact
## Supported API Endpoints
### APIv2
All @FullContact APIv2 endpoints are supported that integrate with [Maltego] entities and includes the following:
1. [Person](https://www.fullcontact.com/developer/docs/person/)
1. [Company](https://www.fullcontact.com/developer/docs/company/)
1. [E-mail Verification](https://www.fullcontact.com/developer/docs/email-verification)
1. [Name](https://www.fullcontact.com/developer/docs/name/)
1. [Location](https://www.fullcontact.com/developer/docs/location/)
1. [Account Stats](https://www.fullcontact.com/developer/docs/account-stats/)

# Maltego
## Maltego Configuration
### Maltego Transforms
All @FullContact APIv2 endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_E-mail Address_" `maltego.EmailAddress` To [`Person`](https://www.fullcontact.com/developer/docs/person/)
1. From "_E-mail Address_" `maltego.EmailAddress` [`Name Normalizer`](https://www.fullcontact.com/developer/docs/name/#name-normalization)
1. From "_E-mail Address_" `maltego.EmailAddress` [`Name Deducer`](https://www.fullcontact.com/developer/docs/name/#name-deducer)
1. From "_E-mail Address_" `maltego.EmailAddress` [`Name Stats`](https://www.fullcontact.com/developer/docs/name/#name-stats)
1. From "_Domain_" `maltego.Domain` To [`Company`](https://www.fullcontact.com/developer/docs/company/)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`E-mail Verification`](https://www.fullcontact.com/developer/docs/email-verification)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Name`](https://www.fullcontact.com/developer/docs/name/)
1. From "_Phrase_" `maltego.Phrase` To [`Location Normalizer`](https://www.fullcontact.com/developer/docs/location/#location-normalization)
1. From "_Phrase_" `maltego.Phrase` To [`Location Enrichment`](https://www.fullcontact.com/developer/docs/location/#location-enrichment)
1. From "_Phrase_" `maltego.Phrase` To [`Account Stats`](https://www.fullcontact.com/developer/docs/account-stats/)

#### Maltego Transform Setting
A "Free" @FullContact API Key is available from their [Developer Portal](https://portal.fullcontact.com/signup)