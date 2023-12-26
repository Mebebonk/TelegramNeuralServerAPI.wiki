```POST``` /infer  
HTTP body  
```images``` - array of image objects  
```width``` - image width  
```height``` - image height  
```channels``` - image channels  
```data``` - base64 encoded image  
```depthType``` - uint8_t  
```useCuda``` - optional true/false  
```unitTypes``` - available neural network types(FACE_DETECTOR, FITTER, AGE_ESTIMATOR, GENDER_ESTIMATOR, EMOTION_ESTIMATOR, MASK_ESTIMATOR, EYE_OPENNESS_ESTIMATOR, LIVENESS_ESTIMATOR, GLASSES_ESTIMATOR)(HUMAN_BODY_DETECTOR, POSE_ESTIMATOR)  
```json
{
  "images": [
    {
      "width": 100,
      "height": 100,
      "channels": 3,
      "data": "/9j/4AAQSkZJRgABAQEASABIAAD/4gxYSUNDX1BST0ZJT...",
      "depthType": "uint8_t"
    },
    {
      "width": 200,
      "height": 200,
      "channels": 3,
      "data": "/9j/4AAQSkZJRgABAQEASABIAAD/4gxYSUNDX1BST0ZJT...",
      "depthType": "uint8_t"
    }
  ],
  "unitTypes": [
    "AGE_ESTIMATOR",
    "GENDER_ESTIMATOR",
    "MASK_ESTIMATOR",
    "FACE_DETECTOR",
    "FITTER"
  ]
}
```
## Specific Unit Types
FACE_RECOGNIZER  
MATCHER_MODULE  
BODY_RE_IDENTIFICATION