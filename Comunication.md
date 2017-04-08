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
  "dev_id": "123",
  "data": {
    "status": 10,
    "measurements": [
      {
        "type": "distance",
        "value": 123
      }
    ]
  }
}
```
* `version` - current communication version
* `dev_id` - device unique id, used for identification
* `data` - block with payload
  * `status` - integer enum value describes current restroom status
    * `0` - free
    * `10` - occupied
  * `measuremets` - raw measuremets values
    * `type` - describe measure type
    * `value` - current measure value