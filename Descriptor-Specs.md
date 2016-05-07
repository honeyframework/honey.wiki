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
        "name": "name-of-palette-colour",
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
    "type": "colour-map",
    "values": [
      {
        "name": "name-of-colour-map",
        "value": "name-of-palette-colour-aliased"
      }
      ...
    ]
  }
}
```
