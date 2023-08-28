## Exemple

```html
<template>
  <div class="text-center">
    <p>{{ example }}</p>
    <Button @click="onChange">
      button
    </Button>
  </div>
</template>

<script lang="ts" setup>
import { ref, } from "vue";

const example = ref("value");

function onChange () {
  example.value = "changed value";
}
</script>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `disabled` | `Boolean` | false | current disabled state of the element as a boolean. |
| `secondary` | `Boolean` | false | secondary color. |
| `hasIcon` | `Boolean` | false | put the icon and text on the same line. |
| `isLoading` | `Boolean` | false | whether the button is in loading state. |
| `isWidthFull` | `Boolean` | false | sets the size to full. |
| `loadingSize` | `"sm" / "md" / "lg"` | sm | defines the size of loader. |
| `type` | `"button" / "submit" / "reset"` | button | type button. |

