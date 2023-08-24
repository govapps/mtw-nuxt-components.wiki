# MTW Nuxt Components Wiki

<img src="https://github.com/govapps/mtw-nuxt-components/raw/main/assets/images/mtw-components-cover.png"/>

Welcome to the Components Wiki! This repository contains a collection of reusable components that can be integrated into Nuxt.js projects to accelerate development and maintain design consistency throughout the application.

## How to Use

### 1. Add in nuxt project with tailwind

``` bash
pnpm add govapps/mtw-nuxt-components
```

### 2. Add config in file `nuxt.config.ts`
``` ts
components: [
  "~/node_modules/mtw-nuxt-components/components"
]
```
### 3. Add config in file `tailwind.config.ts`
``` ts
module.exports = {
  content: [
    "./node_modules/mtw-nuxt-components/components/**/*.{js,vue,ts}",
  ],
``` 

### 3. Use the components:
To use a component in your Nuxt.js project, import it in any component where you want to use it. For example:
```html
<template>
  <div class="text-center">
    <Text is-bold>
      Hi there!
    </text>
    <Switch class="mt-2" :value="true" />
  </div>
</template>
```

## Contribution

If you would like to contribute to this project, feel free to submit pull requests. Be sure to follow inclusion guidelines and follow existing code standards.

## License

This repository is licensed under the MIT License, which means you are free to use, modify, and distribute the components according to the terms of the license.

We hope these components prove valuable for your Nuxt.js project! If you have any questions or suggestions, feel free to open an issue in [this repository](https://github.com/govapps/mtw-nuxt-components). Thank you for contributing and using our components!


