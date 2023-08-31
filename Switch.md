## Exemple

### Basic Usage
```html
<Switch :value="activated" :on-change="onChange" />

<script lang="ts" setup>
import { ref, } from "vue";
const activated = ref(false);

function onChange () {
  activated.value = !activated.value;
}

</script>
```

## Props
| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `value` | `Boolean` |  | defines whether the switch is checked or not |
| `onChange` | `(value: boolean) => void` |  | callback to invoke on value change. |


