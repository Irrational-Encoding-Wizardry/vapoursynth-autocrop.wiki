# Command:  
```acrop.CropProp(clip)```

# Process:  
CropProp will crop with values from frame props that named with "CropTopValue" "CropBottomValue" "CropLeftValue" "CropRightValue". Output is a clip with varying dimensions.

# Example:  
```
clip = core.std.AddBorders(clip, top=4, bottom=4, left=8, right=6, color=[30,140,140])  
clip = core.acrop.CropProp(clip)  
clip = core.resize.Spline36(clip, 1920, 1080)  
```


