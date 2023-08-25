## Exemple

```html
<Dialog
  @onClose="closeModal()"
  :isOpen="true"
  messageAccept="Yes"
  messageCancel="No"
>
  <Text>hi there! fasasf</Text>
</Dialog>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `onClose` | `(Value:boolean)=>void` |  | callback to invoke when dialog is close |
| `isOpen` | `Boolean` | false | specifies whether dialog opens. |
| `messageAccept` | `String` | Require | confirm button text. |
| `messageCancel` | `String` | Require | cancel button text. |

