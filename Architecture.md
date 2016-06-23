This is where we'll go over the high-level view of all the little pieces that make Councilmatic work.

You can think of the project as two distinct and separate halves:

1. A Toronto City Hall API and the scrapers that populate it with data.
1. The Toronto Councilmatic site that builds a pretty experience on this data.

### Toronto City Hall API

### Toronto Councilmatic

#### Terminology

* Toronto Councilmatic. aka `tor-councilmatic`. A Django site that uses the shared `django-councilmatic` library to provide a working site to citizens. City-specific templates, models and views exist here, and may override or extend those provided by the base `django-councilmatic` shared library.
* `django-councilmatic`. aka Councilmatic library. This is a reusable "django app" that provides core functionality shared between city-specific Django sites.
* Open Civic Data. aka OCD. A project that represents a collaborative effort to define common schemas and provide tools for gathering information on government organizations, people, legislation, and events.
* OCD standard/spec. The schema part of the OCD project. It defines the models (events, people, votes, wards, sessions, etc.) and the relations between them. It aspires to be useful in describing any [*deliberative assembly*](https://en.wikipedia.org/wiki/Deliberative_assembly), which is to say any gathering that uses parliamentary procedure. These assemblies be at any level, including municipal (Toronto City Hall), provincial (Legislative Assembly of Ontario), or federal (Canadian Parliament).
* `pupa`. The tool part of the OCD project. It is built specifically to help us scrape and relate the objects in the spec.
* OCD scrapers. Scrapers are often packaged together in a single repo, in which we run the `pupa` tool. The scrapers for each city live in separate city-specific directories. Often we have multiple scrapers per city. For example, Toronto has one scraper for people, one for committees, several for bills, etc. We often scrape multiple models inside each scraper, and this is usually determined by the structure of the site being scraped. The scraper takes shape around the site being scraped. We try to keep scrapers from stepping on one another's toes.
* `scrapers-ca`. The Canada-specific scrapers. The Toronto scrapers live in a `ca_on_toronto` subdirectory. This repo welcomes contributions for scrapers at the federal, provincial and municipal level.
* OCD API. The hosted service that allows our scraped data in the OCD database to be accessed via RESTful API. That main component of this API server is the `imago` Django app. A thin wrapper, [the `toronto-ocd-api.herokuapp.com` repo](https://github.com/CivicTechTO/toronto-ocd-api.herokuapp.com), leverages the `imago` app and creates the API.
* Toronto City Hall API. Another way of referring to the hosted OCD API that we run, which contains only data for Toronto. In theory, an OCD API server can hold data for any and all jurisdictions in Canada or the world, but we have no need to store non-Toronto data.