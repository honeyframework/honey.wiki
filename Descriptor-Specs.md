Specs for each of the `style descriptors`. 

## List of descriptor types

- `type: palette` / [Palette](#palette-spec)
- `type: colour-map` / [Colour Map](#colour-map-spec)
- `type: typography` / [Typography](#typography-spec)

## Palette Spec 

```
{
  "description": {
    "type": "palette",
    "values": [
      {
        "name": "name-of-palette-color",
        "value": "#XXXXXX"
      },
      {
        "name": "name-of-another",
        "value": "#XXXXXX"
      }
    ]
  }
}
```

## Colour Map Spec 

```
{
  "description": {
    "type": "colour-spec",
    "values": [
      {
        "name": "name-of-color-map",
        "value": "name-of-palette-color-aliased"
      }
      ...
    ]
  }
}
```
