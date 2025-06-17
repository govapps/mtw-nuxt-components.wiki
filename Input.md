## Exemples
### Basic Usage

##### Full Name - Use the following code to create an input for capturing the user's full name:
```html
   <Input 
      label="Full Name" 
      id="fullName" 
      name="fullName"
      type="text"
      placeholder="Enter your full name"
      value="João da Silva" />
```
##### Email - Use the following code to create an input to capture the user's email:
```html
   <Input 
     label="Email" 
     id="email" 
     name="email"
     type="email" 
     placeholder="Enter your email address" />
```
##### Password - Use the following code to create an entry to capture the user's password:
```html
   <Input 
     label="Password" 
     id="password" 
     name="password" 
     type="password"
     placeholder="Enter your password" />
```
##### Phone Number - Use the following code to create an entry to capture the user's phone:
```html
    <Input 
       label="Phone Number" 
       id="phoneNumber" 
       name="phoneNumber" 
       type="tel" 
       placeholder="Enter your phone number" />
```
##### Age - Use the following code to create an entry to capture the user's age:
```html
   <Input 
      label="Age" 
      id="age" 
      name="age"
      type="number" 
      placeholder="Enter your age" />
```
##### Search - Use the following code to create an input to capture fetch information:
```html
   <Input 
     label="Search" 
     id="search" 
     name="search"
     type="search" 
     placeholder="Search for something" />
```
##### Input disabled - Use the following code to disable an entry:
```html
   <Input 
      label="Disabled 
      Input" name="disabledInput" 
      type="text" 
      placeholder="This input is disabled"
      disabled />
```
##### Input Error - Use the following code to report an error on input:
```html
   <Input 
     label="Username" 
     name="username" 
     type="text" 
     placeholder="Enter your username" 
     isError />
```
##### TextArea - Use the following code to transform an input into a textarea:
```html
   <Input 
       label="Comments" 
       id="comments" 
       name="comments" 
       type="textarea" 
       placeholder="Enter your comments" 
       value="my comments" 
       variant="textarea" />
```

##### Input helper text - Use the following code to create and display help text in the input:
###### displaying a helper text.
```html
   <Input 
      label="Username"
      name="username" 
      type="text" 
      placeholder="Enter your username" 
      showHelperText 
      helperText="Choose a unique username that you'll use to log in." />
```
###### not displaying a helper text.
```html
   <Input 
     label="Username" 
     name="username" 
     type="text" 
     placeholder="Enter your username" 
     !showHelperText 
     helperText="Choose a unique username that you'll use to log in." />
```

### Functions

##### Input Onchange:

```html
<Input
  id="name"
  label="Name"
  name="name"
  type="text"
  placeholder="Enter your name"
  :on-change="onChange"
/>

<script lang="ts" setup>
 import { ref, } from "vue";

 const name = ref("");

 function onChange (value: string) {
   name.value = value;
 }
</script>
  
```

##### Input OnBlur:

```html
<Input
  id="name"
  label="Name"
  name="name"
  type="text"
  placeholder="Enter your name"
  :on-blur="onBlur"
/>

<script lang="ts" setup>
 import { ref, } from "vue";

 const name = ref("");

 function onBlur (value: string) {
   name.value = value;
 }
</script>
  
```

##### Input Validate:

```html

<template>
  <div>
    <Container>
      <form @submit.prevent="onSend">
        <!--
          Campo de entrada para o login do usuario:
          - O rótulo "Login" é exibido no canto superior a esquerda.
          - "type" está definido como "text" para aceitar tipo de entrada texto.
          - O espaço reservado ("placeholder") instrui o usuário a inserir o login do usuario.
          - ":value" atribui o valor do login ao reactive data "formData.login".
         -->

        <Input
          label="Login"
          type="text"
          placeholder="Entre com o login"
          :value="formData.login"
        />

        <!--
          Campo de entrada para a senha:
          - O rótulo "Senha" é exibido canto superior a esquerda.
          - "name" é o nome do campo no formulário.
          - "type" está definido como "password" para ocultar a entrada do texto.
          - O espaço reservado ("placeholder") instrui o usuário a inserir a senha.
          - ":value" atribui o valor da senha ao reactive data "formData.passwd".
          - "validate-with-on-blur" valida a senha ao perder o foco.
          - ":on-change" chama a função "onChange" ao alterar o valor da senha.
          - ":on-validate" chama a função "onValidate" para tratar a validação.
          - ":validate" usa a função "validatePass" para verificar a senha.
          - ":helper-text" exibe um texto de ajuda, possivelmente um erro de validação.
          - ":validate-on-update" controla a validação no momento da atualização.
        -->

        <Input
          label="Senha"
          name="password"
          type="password"
          placeholder="entre com a senha"
          :value="formData.passwd"
          validate-with-on-blur
          :on-change="onChange"
          :on-validate="onValidate"
          :validate="validatePass"
          :helper-text="'senha deve ser maior que 4 caracteres'"
          :validate-on-update="isValideAll"
        />

        <div>
          <!-- Um botão que, ao ser clicado, dispara um evento para enviar as informações do formulário. -->
          <Button
            loading-size="md"
            is-width-full
            type="submit"
          >
            {{ "Login" }}
          </Button>
        </div>
      </form>
    </Container>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive, } from "vue";

// 'formData' armazena os dados de formulário
const formData = reactive({ login: "", passwd: "" });

// 'formDataValidate' armazena as validações do formulário
const formDataValidate = reactive({ passwd: false });

// validador dos campos
const isValideAll = ref(false);

// Função para atualizar o valor da senha
function onChange (value: string) {
  formData.passwd = value;
}

// Função para validar a senha baseado no erro
function onValidate (erro: boolean) {
  formDataValidate.passwd = erro;
}

// Função para validar a senha exibindo o HelperText e deixando a borda vermelha e atualizando de tiver tudo certo a validação geral
function validatePass (value: string) {
  if (value.length >= 4) {
    return true;
  } else {
    return false;
  }
}

// Função para enviar o Formulario
function onSend (e: Event) {
  e.preventDefault();
  isValideAll.value = true;
}

</script>
 
```

##### Input use validateWhen:

```html
<template>
  <div>
    <Container>
      <!--
        Campo de entrada para o cpf:
        - O rótulo "CPF" é exibido canto superior a esquerda.
        - "name" é o nome do campo.
        - "type" está definido como "text" para a entrada de texto.
        - O espaço reservado ("placeholder") instrui o usuário a inserir o cpf.
        - ":value" atribui o valor do cpf ao reactive data "formData.cpf".
        - ":validate-when" chama a função "validateWhen" para realizar Resquest.
        - ":on-change" chama a função "onChange" ao alterar o valor da senha.
        - ":on-validate" chama a função "onValidate" para tratar a validação.
        - ":validate" usa a função "validateCPF" para verificar os caracteres do cpf.
        - ":helper-text" exibe um texto de ajuda, possivelmente um erro de validação.
      -->
      <Input
        label="CPF"
        name="cpf"
        type="text"
        placeholder="entre com o CPF"
        :value="formData.cpf"
        :validate-when="validateWhen"
        :on-change="onChange"
        :on-validate="onValidate"
        :validate="validateCpf"
        :helper-text="'(CPF) deve conter 11 caracteres'"
      />
    </Container>
  </div>
</template>

<script lang="ts" setup>
import { reactive, } from "vue";

// 'formData' armazena os dados
const formData = reactive({ cpf: "" });

// 'formDataValidate' armazena as validações
const formDataValidate = reactive({ cpf: false });

// Função para atualizar o valor do cpf
function onChange (value: string) {
  formData.cpf = value;
}

// Função para validar o cpf baseado no erro
function onValidate (erro: boolean) {
  formDataValidate.cpf = erro;
}

function validateWhen (value: string) {
  if (value.length > 10) {
    // validate your request here
    return true;
  } else {
    return false;
  }
}

// Função para validar a quantidade de caracteres do cpf
function validateCpf (value: string) {
  if (value.length > 10 && value.length < 12) {
    return true;
  } else {
    return false;
  }
}

</script>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `variant` | `String`  |  "input"    | Specifies the variation: 'input' or 'textarea'; by default, it's an input..        |
| `id` | `String`  |     |   The HTML ID attribute for the input element.      |
| `name` | `String`  |    |   The name of the input element.      |
| `value` | `String`  |     | The text value of the input.        |
| `label` | `String`  |     | The text label for the input.        |
| `type` | `String`  | {"text","textarea","email","password","tel","number","search"}  | The type of input ("text", "password").        |
| `placeholder` | `String`  |     | The placeholder text for the input.        |
| `isError` | `String`  | false    |  Indicates whether an error is present.       |
| `disabled` | `String`  | false    | Disables the input element.        |
| `showHelperText` | `Boolean`  | false    |   Indicates whether to show helper text.     |
| `helperText` | `String`  |     |  The helper text to display.      |
| `validateWithOnBlur` | `Boolean` | false |  |
| `validateOnUpdate` | `Boolean`  | false    |    Validates on input update.     |
| `blockPaste` | `Boolean`  | false    |   Blocks paste events.      |
| `blockCopy` | `Boolean`  | false    |    Blocks copy events.     |
| `iconPosition` | `String`  | null    |    Set icon position.     |
| `onChange`   | (value: string, event: any) => void |  | Callback function on input change.          |
| `onBlur`   | (value: string, event: any) => void |  | Callback function triggered when the input loses focus.         |
| `validateWhen`   | (value: string) => boolean |  | Function to determine when to validate.          |
| `validate`   | (value: string) => boolean |  | Function to perform validation.          |
| `validates`   | [{ validate: (value: string) => boolean; message: string; }] |  | Array of functions to perform validation.          |
| `onValidate`   | (isError: boolean)=> void |  | Callback function after validation.          |

