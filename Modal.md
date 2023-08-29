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
| `onClose` | `() => void` | require | callback to invoke when modal is close |
| `isOpen` | `Boolean` | require | specifies whether modal opens. |


