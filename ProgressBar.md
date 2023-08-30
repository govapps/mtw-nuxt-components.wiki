## Exemple
### Basic Usage
```html
<ProgressBar :progress="50" />
```

### Dynamic
```html
<ProgressBar :progress="progress" />

<script lang="ts" setup>
import { ref, onMounted, onBeforeUnmount, } from "vue";

const progress = ref(0);

const interval = ref();
const startProgress = () => {
  interval.value = setInterval(() => {
    let newValue = progress.value + Math.floor(Math.random() * 10) + 1;

    if (newValue >= 100) {
      newValue = 100;
    }
    progress.value = newValue;
  }, 2000);
};
const endProgress = () => {
  clearInterval(interval.value);
  interval.value = null;
};

onMounted(() => {
  startProgress();
});

onBeforeUnmount(() => {
  endProgress();
});
</script>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `progress` | `Number / String` | require | current value of the progress. |

