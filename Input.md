## Exemples
### Input Standard 

##### Full Name
```html
   <Input label="Full Name" id="fullName" name="fullName" type="text" placeholder="Enter your full name" value="João da Silva" />
```
##### Email
```html
   <Input label="Email" id="email" name="email" type="email" placeholder="Enter your email address" />
```
##### Password
```html
   <Input label="Password" id="password" name="password" type="password" placeholder="Enter your password" />
```
##### Phone Number
```html
   <Input label="Password" id="password" name="password" type="password" placeholder="Enter your password" />
```
##### Age
```html
   <Input label="Age" id="age" name="age" type="number" placeholder="Enter your age" />
```
##### Search 
```html
   <Input label="Search" id="search" name="search" type="search" placeholder="Search for something" />
```
##### Search 
```html
   <Input label="Search" id="search" name="search" type="search" placeholder="Search for something" />
```
##### Input disabled 
```html
   <Input label="Disabled Input" name="disabledInput" type="text" placeholder="This input is disabled" disabled />
```
##### Input disabled 
```html
   <Input label="Disabled Input" name="disabledInput" type="text" placeholder="This input is disabled" disabled />
```
##### Input Error 
```html
   <Input label="Username" name="username" type="text" placeholder="Enter your username" isError />
```
##### TextArea
```html
   <Input label="Comments" id="comments" name="comments" type="text" placeholder="Enter your comments" value="my comments" variant="textarea" />
```

##### Input helper text
###### displaying a helper text.
```html
   <Input label="Username" name="username" type="text" placeholder="Enter your username" showHelperText helperText="Choose a unique username that you'll use to log in." />
```
###### not displaying a helper text.
```html
   <Input label="Username" name="username" type="text" placeholder="Enter your username" !showHelperText helperText="Choose a unique username that you'll use to log in." />
```


## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `variant` | `String`  |  "input"    | Specifies the variation: 'input' or 'textarea'; by default, it's an input..        |
| `id` | `String`  |     |   The HTML ID attribute for the input element.      |
| `name` | `String`  |    |   The name of the input element.      |
| `value` | `String`  |     | The text value of the input.        |
| `label` | `String`  |     | The text label for the input.        |
| `type` | `String`  | "text"    | The type of input ("text", "password").        |
| `placeholder` | `String`  |     | The placeholder text for the input.        |
| `isError` | `String`  | false    |  Indicates whether an error is present.       |
| `disabled` | `String`  | false    | Disables the input element.        |
| `showHelperText` | `Boolean`  | false    |   Indicates whether to show helper text.     |
| `helperText` | `String`  |     |  The helper text to display.      |
| `validateOnUpdate` | `Boolean`  | false    |    Validates on input update.     |
| `blockPaste` | `Boolean`  | false    |   Blocks paste events.      |
| `blockCopy` | `Boolean`  | false    |    Blocks copy events.     |
| `onChange`   | `Function` |  | Callback function on input change.          |
| `validateWhen`   | `Function` |  | Function to determine when to validate.          |
| `validate`   | `Function` |  | Function to perform validation.          |
| `onValidate`   | `Function` |  | Callback function after validation.          |




