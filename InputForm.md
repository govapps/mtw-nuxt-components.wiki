## Examples
### Basic Usage

```html
<InputForm
  field-name="name"
  type="text"
  required
  class="w-full p-3 bg-gray-800 border border-gray-700 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500"
  :form-validate="formValidate"
  @input="formValidate.getInputValidate('name')?.validate()"
/>

<div v-if="formValidate.hasError()" class="text-red-500 text-sm">
  <li v-for="error in formValidate.errors" :key="error.name">
    {{ error.message }}
  </li>
</div>

<script lang="ts" setup>
  import { ref, } from "vue";
  import FormValidate from "~/components/InputForm/FormValidate";
  import InputValidate from "~/components/InputForm/InputValidate";

  const initialFormValidate = new FormValidate([
    new InputValidate({
      name: "name",
      validations: [
        {
          name: "name-min-length",
          message: "O nome deve ter no mínimo 3 caracteres",
          validate: value => value.length >= 3,
        },
      ]
    }),
  ]);

  const formValidate = ref<FormValidate>(initialFormValidate);
  
  const form = reactive({
    name: "",
  });

  function validate () {
    formValidate.value.validate();

    if (!formValidate.value.hasError()) {
      handleSubmit();
    }
  }

  async function handleSubmit () {
    form.mail.name = formValidate.value.getData().name as string;
  };

</script>
```


## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `fieldName` | `String`  |  required    | Input name |
| `formValidate` | `FormValidate`  |    |   Add validations for the input behavior. |
| `type` | `String`  |    |   The name of the input element.      |