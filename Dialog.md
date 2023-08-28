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

```typescript
const dialog = ref(false);

function closeModal() {
  dialog.value = false;
}
```

## Props

| Prop        | Type      | Default  | Description                              |
|-------------|-----------|----------|------------------------------------------|
| `onClose` | `(Value:boolean)=>void` | require | callback to invoke when dialog is close |
| `isOpen` | `Boolean` | false | specifies whether dialog opens. |
| `messageAccept` | `String` | require | confirm button text. |
| `messageCancel` | `String` | require | cancel button text. |

