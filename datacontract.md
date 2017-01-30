# Instance DataService for Compass Test Automation
[Readme](https://git.sami.int.thomsonreuters.com/compass/cta-app-instancedataservice/blob/master/README.md) | [Rest API](restapi) | [DataModel](datamodel) | [DataContract](datacontract) | [Document](document) |[Configuration](configuration)| [Sequence Diagrams](sequencdiagram)


## Instance Data Contracts

### Input
* [Instance update](#instance-update)
* [Instance update state by Execution](#instance-execution-state-update)

#### Instance update:
Contract:
```ruby
{
    "nature": {
        "type": "instances",
        "quality": "update"
      },
    "payload": {
        "query": {
            // one unique field form data model
        },
        "content": {
            // some or all fields from data model except id field
        }        
    }
}
```
Example:
```ruby
{
    "nature": {
        "type": "instances",
        "quality": "update"
      },
    "payload": {
        "query": {
            "hostname": "localhost"
        },
        "content": {
            "ip": "127.0.0.1",
            "properties": {
                "os": "Windows 10 64bits",
                "env": "local"
            }
        }        
    }
}
```

**Notes**

If the instance to update doesn't exist, it will attempt to create it with full passed arguments (query & payload)

For the above example, if there is no instance matching the hostname "localhost", it will attempt to create a new instance:

```ruby
{
    "hostname": "localhost",
    "ip": "127.0.0.1",
    "properties": {
        "os": "Windows 10 64bits",
        "env": "local"
    }
}
```

#### Instance update state by Execution:

See you soon :)