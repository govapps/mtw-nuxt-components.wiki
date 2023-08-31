## Exemple
### Basic Usage
```html
<ListAction
  :title="'item 1'"
  :subtitle="'Lorem Ipsum'"
  :complement="'Lorem ipsum dolor sit amet'"
  :description="'Lorem ipsum dolor sit amet, consectetur adipiscing elit.'"
/>
```
### Interactive
```html
<div v-for="(item, index) in items" :key="index">
  <ListAction
    :title="item.title"
    :subtitle="item.subtitle"
    :complement="item.complement"
    :description="item.description"
    @click="alertItem(item)"
  />
</div>

<script lang="ts"  setup>
import { ref, } from "vue";

const items = ref([
  {
    title: "item1",
    subtitle: "Lorem Ipsum",
    complement: "Lorem ipsum dolor sit amet",
    description: "Lorem ipsum dolor sit amet, consectetur adipiscing elit",
  },
  {
    title: "item2",
    subtitle: "Lorem Ipsum",
    complement: "Lorem ipsum dolor sit amet",
    description: "Lorem ipsum dolor sit amet, consectetur adipiscing elit",
  }
]);

function alertItem (item: any) {
  alert(`You see ${item.title}`);
}
</script>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `title` | `String` | require | sets title of item |
| `subtitle` | `String` | require | sets subtitle of item |
| `complement` | `String` | require | sets complement of item |
| `description` | `String` | require | sets description of item |

