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
### Icon
```html
<Button @click="openModal">
  click
</Button>
<Modal :is-open="open" :on-close="closeModal" has-icon>
  <template #icon>
   <svg
    viewBox="0 0 18 18"
    xmlns="http://www.w3.org/2000/svg"
    class="h-10 w-10"
   >
    <path
     d="M16.1999 14.9343L15.6374 14.0624C15.5249 13.8937 15.4687 13.7249 15.4687 13.528V7.67803C15.4687 6.01865 14.7655 4.47178 13.4718              3.31865C12.4312 2.39053 11.0812 1.7999 9.64678 1.6874V1.1249C9.64678 0.787402 9.36553 0.478027 8.9999 0.478027C8.6624 0.478027 8.35303 0.759277 8.35303 1.1249V1.65928C8.29678 1.65928 8.24053 1.65928 8.18428 1.6874C4.92178 2.05303 2.4749 4.66865 2.4749 7.79053V13.528C2.44678 13.8093 2.39053 13.9499 2.33428 14.0343L1.7999 14.9343C1.63115 15.2155 1.63115 15.553 1.7999 15.8343C1.96865 16.0874 2.2499 16.2562 2.55928 16.2562H8.38115V16.8749C8.38115 17.2124 8.6624 17.5218 9.02803 17.5218C9.36553 17.5218 9.6749 17.2405 9.6749 16.8749V16.2562H15.4687C15.778 16.2562 16.0593 16.0874 16.228 15.8343C16.3968 15.553 16.3968 15.2155 16.1999 14.9343ZM3.23428 14.9905L3.43115 14.653C3.5999 14.3718 3.68428 14.0343 3.74053 13.6405V7.79053C3.74053 5.31553 5.70928 3.23428 8.3249 2.95303C9.92803 2.78428 11.503 3.2624 12.6562 4.2749C13.6687 5.1749 14.2312 6.38428 14.2312 7.67803V13.528C14.2312 13.9499 14.3437 14.3437 14.5968 14.7374L14.7655 14.9905H3.23428Z"
    />
   </svg>
  </template>
  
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

### Size
```html
<Button @click="openModal">
  click
</Button>
<Modal :is-open="open" :on-close="closeModal" size="w-full">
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

## Props
| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `onClose` | `() => void` | require | callback to invoke when modal is close |
| `isOpen` | `Boolean` | require | specifies whether modal opens. |
| `clickOutSideOff` | `Boolean` | false | does not close the modal when clicking outside |
| `hasIcon` | `Boolean` | false | unlock the icon template |
| `size` | `String` | max-w-142.5 | chosen a tailwind class to set a witdh size |

## Slots
| Slot         | Description                              |
|-------------|------------------------------------------|
| `icon` | icon content of the modal. |
| `title` | title content of the modal. |
| `body` | body content of the modal. |
| `footer` | footer content of the modal. |
