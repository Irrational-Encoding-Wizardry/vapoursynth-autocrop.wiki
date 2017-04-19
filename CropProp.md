# Command:  
```acrop.CropProp(clip)```

# Process:  
CropProp will crop with values from frame props that named with "CropTopValue", "CropBottomValue", "CropLeftValue",  "CropRightValue". Output is a clip with varying dimensions.

# Example:  
```
clip = clip = core.ffms2.Source(clip_with_borders_and_prop_values)
clip = core.acrop.CropProp(clip)  
clip = core.resize.Spline36(clip, 1920, 1080)  
```


