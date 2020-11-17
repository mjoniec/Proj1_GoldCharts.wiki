ADR - Architecture Decision Record

No document structure or versioning by date for decisions history. Just a flat list to ctrl+f search through. 

1. Services would be needed between repo/providers and API. For metals API not having to call to external api per each request. Singleton life scope plus reload previously loaded data. If current day is not present then update. Filter for specific from and to dates. Testable layer. 

1. Fallback - idea used for alternate behavior in case of primary flow failure

1. Fallback Metal API - If a request to external api data source is unsuccessfull, fallback service reads data from static json attached to project. 

1. Fallback Currency API - If a request to a database fails, fallback service provides data from generator class. 

1. Polly - library used to provide fallback behavior as a resilience policy to http request pipeline in Metal API. No other policies like timeout, circut-breaker or retry were used in solution so far. 

1. Code First approach used in creating DB. Tables schema taken from model not used in main business flow (empty classes only deriving from readModel but still a separation). Idea aligned with DDD, as model primary goal was to satisfy APIs needs. 

1. CQRS - read-only feature providing APIs. DB tables for Currency populated by a CurrencyDatabaseGenerator project, separate to main business flow, common classes in a separate lib project. No write for Metal data. So read is for end user, write only for admins if present at all. 










