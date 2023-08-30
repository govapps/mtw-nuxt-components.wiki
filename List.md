## Exemple
### Basic Usage
```html
<List :items="items" />

<script lang="ts" setup>
import { ref, } from "vue";

const items = ref([
  {
    title: "item-1",
    desc: "description-1",
    obj: {
      name: "item1",
      description: "description1",
    },
    isUrl: false,
    button: {
      label: "Click-me",
      class: "text-amber-600",
      click: () => {
        alert("#1 Hi there!");
      }
    }
  },
  {
    title: "item-2",
    desc: "description-2",
    obj: {
      name: "item2",
      description: "description2",
    },
    isUrl: false,
    button: {
      label: "Click-me",
      class: "text-green-600",
      click: () => {
        alert("#2 Hi there!");
      }
    }
  }
]);

</script>
```

### Title
```html
<List :title="'Title'" :items="items" />

<script lang="ts" setup>
import { ref, } from "vue";

const items = ref([
 {
    title: "item-1",
    desc: "description-1",
    obj: {
      name: "item1",
      description: "description1",
    },
    isUrl: false,
    button: {
      label: "Click-me",
      class: "text-amber-600",
      click: () => {
        alert("#1 Hi there!");
      }
    }
  },
  {
    title: "item-2",
    desc: "description-2",
    obj: {
      name: "item2",
      description: "description2",
    },
    isUrl: false,
    button: {
      label: "Click-me",
      class: "text-green-600",
      click: () => {
        alert("#2 Hi there!");
      }
    }
  }
]);

</script>
```

### Subtitle
```html
<List :title="'Title'" :subtitle="'Subtitle'" :items="items" />

<script lang="ts" setup>
import { ref, } from "vue";

const items = ref([
  {
    title: "item-1",
    desc: "description-1",
    obj: {
      name: "item1",
      description: "description1",
    },
    isUrl: false,
    button: {
      label: "Click-me",
      class: "",
      click: () => {
        alert("#1 Hi there!");
      }
    }
  },
  {
    title: "item-2",
    desc: "description-2",
    obj: {
      name: "item2",
      description: "description2",
    },
    isUrl: false,
    button: {
      label: "Click-me",
      class: "",
      click: () => {
        alert("#2 Hi there!");
      }
    }
  }
]);

</script>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `title` | `String` |  | sets header's list |
| `subtitle` | `String` |  | sets subtitle's list |
| `items` | `ItemList[]` | require | values of the component |

