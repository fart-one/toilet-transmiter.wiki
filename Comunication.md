# Communication structure
## Topic format
Topic address format:
`/toilet/{office_id}/{dev_id}/{state}`

* `/toilet` - hard prefix
* `{office_id}` - toilet localization uuid, for agregating in groups
* `{dev_id}` - device uuid
* `{state}` - information type `status`, `testament`, etc

## Status communication frame format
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