# Introduction
All API v2 endpoints yet to be deprecated by FullContact and are applicable to Maltego Entities include the following:
1. [Person](https://dashboard.fullcontact.com/api-ref#person-api-v2)
1. [Company](https://www.fullcontact.com/developer/docs/company/)
1. [E-mail Verification](https://www.fullcontact.com/developer/docs/email-verification)
1. ~[Name](https://www.fullcontact.com/developer/docs/name/)~
1. ~[Location](https://www.fullcontact.com/developer/docs/location/)~
1. [Account Stats](https://www.fullcontact.com/developer/docs/account-stats/)

# Transforms

1. From "_E-mail Address_" `maltego.EmailAddress` To [`E-mail Verification`](https://platform.fullcontact.com/docs/apis/verification/request-for-single-email)

## Person
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Person`](https://dashboard.fullcontact.com/api-ref#person-api-v2)
1. From "_Hash_" `maltego.Hash` To [`Person`](https://dashboard.fullcontact.com/api-ref#person-api-v2)
1. From "_Telephone_" to [`Person`](https://dashboard.fullcontact.com/api-ref#person-api-v2)
1. From "_Twitter_" to [`Person`](https://dashboard.fullcontact.com/api-ref#person-api-v2)

## Name
1. ~From "_Phrase_" `maltego.Phrase` To [`Name Normalizer`](https://www.fullcontact.com/developer/docs/name/#name-normalization)~
1. ~From "_Alias_" `maltego.Alias` To [`Name Deducer`](https://www.fullcontact.com/developer/docs/name/#name-deducer)~
1. ~From "_E-mail Address_" `maltego.EmailAddress` To [`Name Deducer`](https://www.fullcontact.com/developer/docs/name/#name-deducer)~
1. ~From "_Person_" `maltego.Person` To [`Name Parser`](https://www.fullcontact.com/developer/docs/name/#name-parser)~
1. ~From "_Person_" `maltego.Person` To [`Name Stats`](https://www.fullcontact.com/developer/docs/name/#name-stats)~

## Company
1. From "_Domain_" `maltego.Domain` To [`Company Lookup`](https://dashboard.fullcontact.com/api-ref#company-api-v2)
1. From "_Company_" `maltego.Company` To [`Company Lookup`](https://dashboard.fullcontact.com/api-ref#company-api-v2)

## Location
1. ~From "_Phrase_" `maltego.Phrase` To [`Location Normalizer`](https://www.fullcontact.com/developer/docs/location/#location-normalization)~
1. ~From "_Location_" `maltego.Location` To [`Location Enrichment`](https://www.fullcontact.com/developer/docs/location/#location-enrichment)~

All @FullContact APIv2 endpoints are subject to the [FullContact Services Agreement](https://www.fullcontact.com/services-agreement/)

# HTTP Status Codes

v2 API Endpoint | v2 API Key | v3 API Key |
----------------|------------|------------|
[Email Verification](https://www.fullcontact.com/developer/docs/email-verification) | 403 | 403 |
[Person [Deduce Name]](https://www.fullcontact.com/developer/docs/name/#name-deducer) | 410 | 410 |
[Person [Statistics of Name]](https://www.fullcontact.com/developer/docs/name/#name-stats) | 410 | 410 |
[Location [Enrichment]](https://www.fullcontact.com/developer/docs/location/#location-enrichment) | 410 | 410 |
[Location [Normalization]](https://www.fullcontact.com/developer/docs/location/#location-normalization) | 410 | 410 |
[Company (Domain)](https://dashboard.fullcontact.com/api-ref#company-api-v2) | 200 | 200 |
[Company (Name)](https://dashboard.fullcontact.com/api-ref#company-api-v2) | 200 | 200 |
[Person [Twitter]](https://dashboard.fullcontact.com/api-ref#person-api-v2) | 200 | 200 |
[Person [Telephone]](https://dashboard.fullcontact.com/api-ref#person-api-v2) | 200 | 200 |
[Person [Email Hash]](https://dashboard.fullcontact.com/api-ref#person-api-v2) | 200 | 200 |

