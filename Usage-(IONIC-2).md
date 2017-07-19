**Important:** Description for usage with IONIC 1 is currently not provided.

## Initializing the library

**1.** In your target service (e.g. network service) add the following:

```typescript
/*
Import the midata library out of the npm modules into your project.
Declare variable midata of type Midata.
*/

import {Midata} from 'midata';

let midata: Midata;

...
```
**Note:** For detailed information about IONIC 2 services see [here](https://www.joshmorony.com/an-in-depth-explanation-of-providers-in-ionic-2/ "Providers in IONIC 2")


***
**2.** Initialize the midata object within your service's constructor:

```typescript
/*
Important: The app name (2nd statement, in this case 'oauth2test') must match the internal app name 
that you configured upon registration of your application on MIDATA.
*/

@Injectable()
export class NetworkService {
 
   constructor(...) {
   
   ... 
  
   midata = new Midata("https://test.midata.coop","oauth2test");

   }

...
```