## Exemple

### Basic Usage
```html
<Button @click="openModal">
  click
</Button>
<Modal :is-open="open" :on-close="closeModal">
  <template #body>
    Hi there!
  </template>
</Modal>

<script lang="ts" setup>
import { ref, } from "vue";

const open = ref(false);

function openModal () {
  open.value = true;
}
function closeModal () {
  open.value = false;
}

</script>

```

## Props
| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `onClose` | `() => void` | require | width of the circle |
| `isOpen` | `Boolean` | require | width of the circle |


