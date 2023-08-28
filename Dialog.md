## Exemple
### Basic Usage
```html
<Button @click="openModal">
  Click-me
</Button>
<Dialog
  :is-open="dialog"
  message-accept="Yes"
  message-cancel="No"
  :on-close="closeModal"
>
  <template #title>
    hello world
  </template>
  <template #body>
    hi there, do you confirm this?
  </template>
</Dialog>

<script lang="ts" setup>
import { ref, } from "vue";

const dialog = ref(false);

function openModal () {
  dialog.value = true;
}

function closeModal () {
  dialog.value = false;
}
</script>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `onClose` | `(Value:boolean)=>void` | require | callback to invoke when dialog is close |
| `isOpen` | `Boolean` | require | specifies whether dialog opens. |
| `messageAccept` | `String` | require | confirm button text. |
| `messageCancel` | `String` | require | cancel button text. |

