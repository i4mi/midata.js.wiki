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

You can now access the Midata library using the midata object.

## Authentication using OAuth 2.0

**1.** Add a login method in your network provider (e.g. network service):

```typescript
@Injectable()
export class NetworkService {
 
    constructor(...) {
   
    ... 
  
    }

...

   /*
   Login onto MIDATA using OAuth 2.0
   The return statement simply passes the Promise returned from the Midata library back to the caller
   */
 
   login(){
    return midata.authenticate();
   }

```

**2.** In your target page inject your NetworkService and let it access the MIDATA library:

```typescript
import {Page} from 'ionic/ionic';
import {NetworkService} from './service';
   
   @Component({
   selector: 'page-target',
   templateUrl: 'target.html'
   })
   
   export class TargetPage {

     // Inject your network provider (this is a commonly used design pattern)

     constructor(private data: NetworkService) {
     
       ...
       
     }
     
   ...
    
     /*
     Call the login method of your network provider.
     This will either return a fulfilled or rejected promise.
     In case of a fulfilled promise the then-block will be executed. Otherwise the catch clause will be
     processed. In your application the onLogin() method is typically invoked upon user action (e.g. button click)
     */

     onLogin(){
       this.data.login().then(response => {
         console.log(response);
   
         // Implement your logic (e.g. push welcome site, do stuff, etc.)
                
       }).catch((error) => {
         console.log(error);

         // Implement your error handling logic

       });
   }
```

**Note:** For more information regarding JavaScript promises see [here](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Promise "JavaScript promises")


## Interacting with MIDATA's FHIR API

// TODO ;-)