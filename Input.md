## Exemples
### 1° Standard 
#### Example Input
```html

   <Input 
      variant="input"
      label="Nome"
      name="nome"
      type="text"
      placeholder="Digite seu nome"
      value="João da Silva"
     />
```
#### Example TextArea

```html
   <Input 
      variant="textarea"
      label="Nome"
      name="nome"
      type="text"
      placeholder="Digite seu nome"
      value="João da Silva"
     />

```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `variant` | `String`  |  "input"    | pass an 'input' or 'textarea' to use these variations by default it is an input.        |
| `id` | `String`  |  " "   |         |
| `name` | `String`  |  " "   |         |
| `value` | `String`  |  " "   | text value.        |
| `label` | `String`  |  " "   | text label.        |
| `type` | `String`  | "text"    | type input.        |
| `placeholder` | `String`  | " "    | text input.        |
| `isError` | `String`  | false    |         |
| `disabled` | `String`  | false    | disabled input.        |
| `showHelperText` | `Boolean`  | false    |        |
| `helperText` | `String`  | " "    |        |
| `validateOnUpdate` | `Boolean`  | false    |         |
| `blockPaste` | `Boolean`  | false    |         |
| `blockCopy` | `Boolean`  | false    |         |
| `onChange`   | `Function` |  | function element.          |
| `validateWhen`   | `Function` |  | function element.          |
| `validate`   | `Function` |  | function element.          |
| `onValidate`   | `Function` |  | function element.          |





Co-authored-by: RafaelPanisset<rafaelpani99@gmail.com>