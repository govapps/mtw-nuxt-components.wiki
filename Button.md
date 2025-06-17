## Exemple

### Basic Usage
```html
<p>{{ example }}</p>
<Button @click="onChange">
  Click-me
</Button>

<script lang="ts" setup>
import { ref, } from "vue";

const example = ref("value");

function onChange () {
  example.value = "changed value";
}
</script>
```

### Disabled
```html
<Button :disabled="true" @click="onChange">
  Click-me
</Button>
```

### Secondary
```html
<Button :secondary="true" @click="onChange">
  Click-me
</Button>
```

### HasIcon
```html
<Button :has-icon="true" @click="onChange">
  <svg
    xmlns="http://www.w3.org/2000/svg"
    fill="none"
    viewBox="0 0 24 24"
    stroke-width="1.5"
    stroke="currentColor"
    class="w-5 h-5"
  >
    <path stroke-linecap="round" stroke-linejoin="round" d="M4.5 12.75l6 6 9-13.5" />
  </svg>
  click-me
</Button>
```

### IsLoading
```html
<Button :is-loading="isLoading" @click="onChange">
  click-me
</Button>

<script lang="ts" setup>
import { ref, } from "vue";

const isLoading = ref(false);

function onChange () {
  isLoading.value = true;
  setTimeout(() => {
    isLoading.value = false;
  }, 2000);
}
</script>
```

### LoadingSize
```html
<Button :is-loading="isLoading" :loading-size="'lg'" @click="onChange">
  click-me
</Button>

<script lang="ts" setup>
import { ref, } from "vue";

const isLoading = ref(false);

function onChange () {
  isLoading.value = true;
  setTimeout(() => {
    isLoading.value = false;
  }, 2000);
}
</script>
```

### IsWidthFull
```html
<Button :is-width-full="true" @click="onChange">
  click-me
</Button>
```

### Type
```html
<Button :type="'button'" @click="onChange">
  button
</Button>

<Button :type="'submit'" @click="onChange">
  submit
</Button>

<Button :type="'reset'" @click="onChange">
  reset
</Button>
```

### styleButton
```html
<Button style-button="roundedFull" @click="onChange" >
  click-me
</Button>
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
| `styleButton` | `"rounded" / "roundedFull" / "outlineRounded"` | rounded | button shape. |

