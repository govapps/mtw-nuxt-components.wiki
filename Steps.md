## Exemple

### Basic Usage
```html
<Steps :current-stage="1" :steps="steps" />

<script lang="ts" setup>
import { ref, } from "vue";
const steps = ref(["step 1", "step 2", "step 3", "step 4"]);

</script>
```
### Interactive
```html
<Steps :current-stage="currentStage" :steps="steps" />
<Button @click="backStep">
  Back
</Button>
<Button @click="nextStep">
  Next
</Button>

<script lang="ts" setup>
import { ref, } from "vue";

const steps = ref(["step 1", "step 2", "step 3", "step 4"]);
const currentStage = ref(0);

function nextStep () {
  if (currentStage.value !== steps.value.length) {
    currentStage.value += 1;
  }
}

function backStep () {
  if (currentStage.value !== 0) {
    currentStage.value -= 1;
  }
}
</script>
```
## Props
| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `currentStage` | `Number` | require | current step |
| `steps` | `String[]` | require | an array of menuitems |


