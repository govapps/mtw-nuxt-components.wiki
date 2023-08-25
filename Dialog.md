## Exemple

```html
<Dialog
    :is-open="dialog"
    message-accept="Yes"
    message-cancel="No"
    :on-close="closeModal"
  >
    <template #title>
      hello world
    </template>
    <template #body>
      hi there, do you confirm this?
    </template>
  </Dialog>
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `onClose` | `(Value:boolean)=>void` |  | callback to invoke when dialog is close |
| `isOpen` | `Boolean` | false | specifies whether dialog opens. |
| `messageAccept` | `String` | Require | confirm button text. |
| `messageCancel` | `String` | Require | cancel button text. |

