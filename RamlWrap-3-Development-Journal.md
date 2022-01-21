At the time of writing, the future of RamlWrap is under consideration: 

1. RAML is dead, long live OpenAPI spec. (Mulesoft has joined the consortium, and it makes sense for this standardisation. The things we like about RAML (especially the schema support) are all available in OpenAPI). 
2. The API parsing is available in other libraries, which means we could take that and focus on the API generation/stubbing features.
3. Most other OpenAPI Python / Django (and Flask) focus on reversing your code into an API spec, where this works in reverse - it forces your code to meet the API spec.
4. ~We could finally make the vision of this working with Flask~

One big question is whether we bother to make the documentor in version 3, or drop that and suggest people use another library (or split that library out?) There are some good open-API-documenter (and sample) libraries/applications out there. This has general agreement from the current batch of users. It would be nice to have a suggestion of a good, compatible library or tool-chain for spec publishing.

Main features for version 3:

1. Better support for the full OpenAPI standard (via a lib)
2. Generate a list of API's from a spec and add to the URLs
3. Create the wrapper functions that will produce examples, or call the mapped functions
4. Fix the mapper for different verb types (feature request)

Minor things:

5. Moving ramlwrap from Jmons personal space to the invalidentry space
6. Appointing a second (or even a third) package maintainer to allow swifter releases.
5. Consider Django / Flask support from day 1.

---

Validation Requirements:

1. Content type & Body schema validation
2. Dynamic urls (done by the dispatcher)
3. Query parameters
4. Non-specific body (i.e. form post parameters?)

Flexibility:

1. Multiple example / content type of up and reply - default or selector
2. Error handling (as per ramlwrap 1/2)
3. Definition of endpoints for HTTP verbs in config allowing specific routing for POST/GET etc.

Currently only targeting OpenAPI 3 / 3.1