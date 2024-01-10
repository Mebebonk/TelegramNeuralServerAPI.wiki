# Data types
## image
* width - image width
* height - image height
* channels - image channels
* data - base64 encoded image
* depthType - uint8_t  

## useCuda
bool  

## unitTypes
array of strings(FACE_DETECTOR, FITTER, AGE_ESTIMATOR, GENDER_ESTIMATOR, EMOTION_ESTIMATOR, MASK_ESTIMATOR, EYE_OPENNESS_ESTIMATOR, LIVENESS_ESTIMATOR, GLASSES_ESTIMATOR)(HUMAN_BODY_DETECTOR, POSE_ESTIMATOR)  
EYE_OPENNESS_ESTIMATOR needs FITTER  

# Requests
## /infer
```POST```  
HTTP body  
```images``` - array of image objects  
```useCuda``` - optional true/false **works if images >= 5**  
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
## /recognize
```POST```  
HTTP body  
```images``` - array of image objects  
```referenceImage``` - image object for searching  
```useCuda``` - optional true/false **works if images >= 5**  
```json
{
  "referenceImage": {
      "width": 100,
      "height": 100,
      "channels": 3,
      "data": "/9j/4AAQSkZJRgABAQEASABIAAD/4gxYSUNDX1BST0ZJT...",
      "depthType": "uint8_t"
  },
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
  "useCuda": true
}
```

## /recognize - "deprecated"
```GET```  
HTTP body  
```firstImage``` - image object  
```secondImage``` - image object  
```json
{
  "firstImage": {
      "width": 100,
      "height": 100,
      "channels": 3,
      "data": "/9j/4AAQSkZJRgABAQEASABIAAD/4gxYSUNDX1BST0ZJT...",
      "depthType": "uint8_t"
  },
  "secondImage": {
      "width": 100,
      "height": 100,
      "channels": 3,
      "data": "/9j/4AAQSkZJRgABAQEASABIAAD/4gxYSUNDX1BST0ZJT...",
      "depthType": "uint8_t"
  }
}
```

## /body_reidentify
```POST```  
HTTP body  
```referenceImage``` - image object  
```images``` - array of image objects  
```json
{
  "firstImage": {
    "width": 100,
    "height": 100,
    "channels": 3,
    "data": "/9j/4AAQSkZJRgABAQEASABIAAD/4gxYSUNDX1BST0ZJT...",
    "depthType": "uint8_t"
  },
  "secondImage": {
    "width": 100,
    "height": 100,
    "channels": 3,
    "data": "/9j/4AAQSkZJRgABAQEASABIAAD/4gxYSUNDX1BST0ZJT...",
    "depthType": "uint8_t"
  }
}
```