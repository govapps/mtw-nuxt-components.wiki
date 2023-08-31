## Exemple

### Variant - Tags
```html
<!-- H1 -->
<Text variant="h1">
  Hi there! 
</text>

<!-- h2 -->
<Text variant="h2">
  Hi there! 
</text>

<!-- h3 -->
<Text variant="h3">
  Hi there! 
</text>

<!-- h4 -->
<Text variant="h4">
  Hi there! 
</text>

<!-- h5 -->
<Text variant="h5">
  Hi there! 
</text>

<!-- h6 -->
<Text variant="h6">
  Hi there! 
</text>

<!-- P -->
<Text variant="p">
  Hi there! 
</text>
```

### Type
```html
<!-- title -->
<Text type="title">
  Hi there! 
</text>

<!-- subtitle -->
<Text type="subtitle">
  Hi there! 
</text>

<!-- base -->
<Text type="base">
  Hi there! 
</text>
```

### Center
```html
<Text :center="true">
  Hi there! 
</text>
```

### Bold
```html
<Text is-bold>
  Hi there! 
</text>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `type` | `"title" / "subtitle"/ "base"`  |     | text size        |
| `is-bold`   | `Boolean` | Required | bold text          |
| `variant`  | `String`  | p     | variant element         |
| `center`  | `Boolean`  | Required     | center the element         |

