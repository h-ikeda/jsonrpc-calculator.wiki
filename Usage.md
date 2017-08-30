POST your data model formatted with JSONRPC, and it returns the analyzed response as a JSONRPC response.

POST:
```json
{
    "jsonrpc": "2.0",
    "id": "id string",
    "method": "method string",
    "params": ["object or array"]
}
```
Response:
```json
{
    "jsonrpc": "2.0",
    "id": "id string",
    "result": "analyzed result"
}
```
or on error:
```json
{
    "jsonrpc": "2.0",
    "id": "id string",
    "error": {
        "code": -32000,
        "message": "error message"
    }
}
```
### Methods
#### frame.calculate
##### Discription
Analyze frame structure's node displacements.
##### Params
```json
{
    "model": {
        "nodes": {
            "id": 0,
            "x": 0,
            "y": 0,
            "z": 0
        },
        "lines": {
        
        },
        "sections": {
        
        },
        "materials": {
        
        },
        "boundaries": {
        
        },
        "nodeLoads": {
        
        }
    }
}
```
##### Result
```json
{
    "displacements": {
        "node_id": {
            "x": 0,
            "y": 0,
            "z": 0
        }
    }
}
```
#### frame_calculate
##### Discription
Analyze frame structure's node displacements.
##### Params
```json
{
    "frameModel": {
        "nodes": {
            "id": 0,
            "x": 0,
            "y": 0,
            "z": 0
        },
        "lines": {
        
        },
        "boundaries": {
        
        },
        "nodeLoads": {
        
        }
    }
}
```
##### Result
```json
{
    "displacements": {
        "node_id": {
            "x": 0,
            "y": 0,
            "z": 0
        }
    }
}
```