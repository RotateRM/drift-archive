# Optional in-game hover previews

1. Copy a screenshot into this folder, for example `neon-blue.jpg`.
2. Open `public/data/hover-images.json`.
3. Add the item's stable key and relative image path:

```json
{
  "standard||Car Neon|123": "hover-images/neon-blue.jpg"
}
```

The stable key format is `scope|eventCode|itemType|databaseId`. Copy the exact values from `public/data/catalog.json`. Visitors must explicitly enable **In-game hover previews**, so these images remain off by default.
