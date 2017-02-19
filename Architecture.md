## Overview
1. **Collect information about JS API's from multiple data sources** One example of a data source is [Microsoft's API Catalogue](https://developer.microsoft.com/en-us/microsoft-edge/platform/catalog/). Providers collect data from data sources and return an array of records (`Array<RecordType>`). These records include information, such as the names and prototype chains of each API. The data source for these API's is stored in `src/providers/api-catalogue/microsoft-api-catalog-data.json`. (https://github.com/amilajack/compat-db/blob/master/src/providers/ProviderType.js)

2. Use the records collected from step 1 and generate snippets of code to be run inside browsers. These generated tests will be ran against certain browsers in order to determine if an API is supported or not.

3. These tests will be run against certain versions of browsers. Webdriverio is the library that we use to send these tests to servers which run test tests against browsers. [AssertionFormatter](https://github.com/amilajack/compat-db/blob/master/src/assertions/AssertionFormatter.js) is responsible for the generation of these tests. The service that runs runs these tests on browsers is Saucelabs. The results of running these tests these tests will be stored to a temporary database after they have finished running on Saucelabs. See [DatabaseType](https://github.com/amilajack/compat-db/blob/master/src/DatabaseType.js) for more details of what the structure of the temporary database will look like.

4. Collect all the results from the database and format them into a usable manner. Split the temporary database into `all.json` (all the records of the temporary database), `css.json` (only the css records in the tmp database), and `js.json` (only the js records in the tmp database). These `json` files will be provided to the user along with an node API interface to them. Users can import whichever database they choose. Splitting the database into multiple `json` files allows faster traversal.

## Architecture Diagram

![compat-db architecture explaination](https://raw.githubusercontent.com/amilajack/compat-db/master/img/compat-db-architecture.jpg)