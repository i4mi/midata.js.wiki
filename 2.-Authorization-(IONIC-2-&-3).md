## Authentication on midata
Before you can implement the authentication you need the following two preconditions:
* App registered on the midata instance (given with MIDATA_URL)
* User Account on the midata instance

**STEP 1:** Create the authentication function. In this example the function returns a promise

```typescript

import { Midata } from 'midata';

@Injectable()
export class MidataService {

    ...

    authenticate(): Promise<any> {
        ...
    }

}

```