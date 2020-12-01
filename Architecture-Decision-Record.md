ADR - Architecture Decision Record

No document structure or versioning by date for decisions history. Just a flat list to ctrl+f search through. 

1. **3 APIs** and 3 projects, 1 for metal data, 1 for currency data, 1 for meshing metal and currency data together to match request 

1. **Fallback Resilience Policy** used in **Metal API** for **httpClient** calling external data provider. **Polly** - library used to add fallback behavior to http request pipeline. No other policies like timeout, circut-breaker or retry were used in solution so far. If a request fails, static json attached to project is used as a source. Both providers (api and fallback) implement the same interface.

1. **Fallback Currency API** - If a request to a database fails, fallback service provides data from generator class. 

1. **Code First** approach used in creating DB. Tables schema taken from model not used in main business flow (empty classes only deriving from readModel but still a separation). Idea aligned with DDD, as model primary goal was to satisfy APIs needs. 

1. **CQRS**- read-only feature providing APIs. DB tables for Currency populated by a CurrencyDatabaseGenerator project, separate to main business flow, common classes in a separate lib project. No write for Metal data. So read is for end user, write only for admins if present at all. 

1. **Layer architecture** within metal and currency projects. Services for processing data needed. Repositories or providers to get data. Controllers to handle http in/out operations. 

1. **Pipes and Filters architecture** within Gldcharts API. Metal and Curency data needs to be filled with missing dates to have common timeline. Data needs to be meshed together if for egzample gold prices are given is USD by default. During processing each operation may be layered or not as a filter, together forming dynamic pipe from request to result. 

1. **IServiceProvider** injected in constructors in various controllers and services. Used to retrieve what implementation of data provider/repository (actual or fallback) is to be instantiated (from ones registered in **IServiceCollection**). Services names in appsetting.json. No more advanced solution like IEnumerable with implementation types needed here. 

1. Database used by 2 projects: Generator and Currency API. Common logic extracted to separate project **CurrencyDataProvider** (probably should get renamed).  

(TODO) Services would be needed between repo/providers and API. For metals API not having to call to external api per each request. Singleton life scope plus reload previously loaded data. If current day is not present then update. Filter for specific from and to dates. Testable layer. 
Sateless. Nie singletor tylko per request jak sie nazywa??





