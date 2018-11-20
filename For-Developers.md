## Initial setup

`$ npm install`

## Build

With autocompile:

`$ npm run dev`

Autorun tests:

`$ npm run test`

Build for production in the dist directory:

`$ npm run build`

## Structure
The midata.js library has the following file structure (inside the source folder)
>   * errors: **[folder]** all additional error logs should be in here
>     * index.ts: _[file]_ exports all errors
>     * InvalidCallError.ts: _[file]_
>     * MappingError.ts: _[file]_
>     * MidataJSError.ts: _[file]_
>     * UnknownEndpointError.ts: _[file]_
>   * resources: **[folder]** contains all folders and files, that are needed for the extended resources
>     * categoryTypes: **[folder]** contains all pre-defined categories (extending the resources)
>       * bloodPreassure.ts: _[file]_
>       * bodyHeight.ts: _[file]_
>       * bodyWeight.ts: _[file]_
>       * handedness.ts: _[file]_
>       * heartRate.ts: _[file]_
>       * hemoglobin.ts: _[file]_
>       * imageMedia.ts: _[file]_
>       * stepsCount.ts: _[file]_
>       * temperature.ts: _[file]_
>     * resourceTypes: **[folder]** contains the implemented extended fhir resources
>       * bundle.ts: _[file]_
>       * composition.ts: _[file]_
>       * media.ts: _[file]_
>       * medicationStatement.ts: _[file]_
>       * observation.ts: _[file]_
>       * patient.ts: _[file]_
>       * questionnaire.ts: _[file]_
>       * questionnaireResponse.ts: _[file]_
>       * resource.ts: _[file]_
>     * basicTypes.ts: _[file]_ contains all basic types of the required fiels of the implemented resources. like the different statuses
>     * categories.ts: _[file]_ contains the basic categories like vital sign or survey
>     * coding.ts: _[file]_ contains all pre-definable codings of the implemented resources
>     * index.ts _[file]_ exports all classes and files of this sub-dir
>     * registry.ts: _[file]_ handles the registered resource and categories (`@registerResource('name', 'key')`)
>     * util.ts: _[file]_ 
>   * api.ts: _[file]_ request and response types
>   * index.ts: _[file]_ exports everithing
>   * Midata.js: _[file]_ ? deprecated ?
>   * Midata.ts: _[file]_ authentication, refresh of user sessions according oAuth 2.0 and save, update, delete of resources according SMART on FHIR
>   * util.ts: _[file]_

