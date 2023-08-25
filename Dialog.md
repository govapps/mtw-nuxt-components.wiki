## Exemple

```html
<Dialog
  @on-close="closeModal()"
  :is-open="true"
  message-accept="Yes"
  message-cancel="No"
>
  <Text>hi there!</Text>
</Dialog>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `onClose` | `(Value:boolean)=>void` |  | callback to invoke when dialog is close |
| `isOpen` | `Boolean` | false | specifies whether dialog opens. |
| `messageAccept` | `String` | Require | confirm button text. |
| `messageCancel` | `String` | Require | cancel button text. |

