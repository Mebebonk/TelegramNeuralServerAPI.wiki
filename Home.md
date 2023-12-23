```POST``` /infer  
HTTP body  
```width``` - image width  
```height``` - image height  
```channels``` - image channels  
```data``` - base64 encoded image  
```depthType``` - uint8_t  
```useCuda``` - optional true/false  
```json
{
  "width": 100,
  "height": 100,
  "channels": 3,
  "data": "/9j/4AAQSkZJRgABAQEASABIAAD/4gxYSUNDX1BST0ZJT...",
  "depthType": "uint8_t"
}
```