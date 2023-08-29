## Exemple

### Basic Usage
```html
<Button @click="openModal">
  click
</Button>
<Modal :is-open="open" :on-close="closeModal">
  <template #body>
    Body content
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

### Title
```html
<Button @click="openModal">
  click
</Button>
<Modal :is-open="open" :on-close="closeModal">
  <template #title>
    Title content
  </template>
  <template #body>
    Body content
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

### Footer
```html
<Button @click="openModal">
  click
</Button>
<Modal :is-open="open" :on-close="closeModal">
  <template #body>
    Body content
  </template>
  <template #footer>
    Footer content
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

## Slots
| Slot         | Description                              |
|-------------|------------------------------------------|
| `title` | title content of the modal. |
| `body` | body content of the modal. |
| `footer` | footer content of the modal. |
