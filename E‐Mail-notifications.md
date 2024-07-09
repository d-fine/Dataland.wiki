
## E-Mail notifications
| To                  | Action                                   | Trigger conditions                                  |
|---------------------|------------------------------------------|-----------------------------------------------------|
| User                | Data request status changes to closed    | Request stale for 30 days or by Admin               |
| User                | Data request status changes to answered  | Upload of requested dataset                         |
| Internal recipients | Bulk data request is placed              |                                                     |
| Internal recipients | Single data request is placed            | if no contacts specified                            |
| Provided contacts   | Single data request is placed            | if contacts specified                               |
| Provided contacts   | Single data request is altered (patched) | User or Admin alters request and specifies contacts |
| Internal recipients | Company ownership is requested           |                                                     |
| User                | Company ownership is granted to user     |                                                     |
