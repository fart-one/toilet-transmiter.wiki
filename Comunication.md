# Communication structure
## Topic format
Topic address format:
`projects/{project-id}/companies/{company-id}/address/{address}/floors/{floor}/rooms/{room}/device-types/{device-type}/devices/{device-id}/messages-types/{message-type-enum}`

* `project-id` - hard-prefix for project
* `company-id` - unique client company identification
* `address` - building address slug
* `floor` - number of floor in building
* `room` - slug for room
* `device-type` - harcoded device type, for example: `toilet-beacon` or `flower-beacon`
* `device-id` - uuid of device (chip-id)
* `message-type-enum` - type of messages in topic
  - `status` - status of device and measurements
  - `lwat` - **last will and testament**, should contain status frame with `unknown` status if possible
  - `meta` -  information about beacon: type, alias/name, location information, placement and another configured parameters

## Status communication frame format (example for toilet-beacon)
```json
{
  "version": "1",
  "device_id": "123",
  "payload": {
    "status": 10,
    "measurements": [
      {
        "type": "distance",
        "value": 123
      },
      {
        "type": "methane",
        "value": 123
      },
      {
        "type": "movement",
        "status": true
      }
    ]
  }
}
```
* `version` - current communication version
* `device_id` - device unique id, used for identification
* `payload` - block with payload
  * `status` - integer enum value describes current restroom status
    * `0` - unknown
    * `10` - free
    * `20` - occupied
  * `measuremets` - raw measuremets values
    * `type` - describe measure type
    * `value` - current measure value
    * `status` -