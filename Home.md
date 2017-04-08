# Fart-One beacon

## message json format
**Example:**

    {
        "device_id": 12345678,
        "measurements": [
            {
                "distance": 123
            },
            {
                "methane": 123
            }
        ],
        "status": 0,
        "version": 0
    }

* device_id - equal to ESP8266 chip id (32-bit integer)
* measurements - array full of very important measurements
** distance - measured distance between sensor and ... something - that how we know if toilet is occupied (int0
** methane - level of methane in the toiled (int) [_not measured jet_]
** (...) - time will tell what else wi will measure ... noice level maybe ? :P
* status - this field define if toilet is occupied (int)
** 0 - not occupied
** 10 - occupied
** 520 -  unknown
* version - firmware version (int)