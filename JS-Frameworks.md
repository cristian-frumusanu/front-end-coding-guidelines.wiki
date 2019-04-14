Source: [Vue.js Style Guide](https://vuejs.org/v2/style-guide/)

Here are some (hopefully) generally applicable rules for writing components in JavaScript frameworks (but at the time of writing, focused on the Vue.js framework).

## [Multi-word component names](https://vuejs.org/v2/style-guide/#Multi-word-component-names-essential)
Component names should always be multi-word, except for root `App` components, and built-in components provided by Vue, such as `<transition>` or `<component>`.

This [prevents conflicts](http://w3c.github.io/webcomponents/spec/custom/#valid-custom-element-name) with existing and future HTML elements, since all HTML elements are a single word.
```javascript
// Bad
Vue.component('todo', {
  // ...
})
export default {
  name: 'Todo',
  // ...
}
```
```javascript
// Good
Vue.component('todo-item', {
  // ...
})
export default {
  name: 'TodoItem',
  // ...
}
```

## [Component style scoping](https://vuejs.org/v2/style-guide/#Component-style-scoping-essential)
For applications, styles in a top-level `App` component and in layout components may be global, but all other components should always be scoped.

This is only relevant for single-file components. It does not require that the `scoped` attribute be used. Scoping could be through CSS modules, a class-based strategy such as [BEM](http://getbem.com/), or another library/convention.

**Component libraries, however, should prefer a class-based strategy instead of using the** `scoped` **attribute.**

This makes overriding internal styles easier, with human-readable class names that don’t have too high specificity but are still very unlikely to result in a conflict.
```javascript
// Bad
<template>
  <button class="btn btn-close">X</button>
</template>

<style>
.btn-close {
  background-color: red;
}
</style>
```
```javascript
// Good
<template>
  <button class="button button-close">X</button>
</template>

<!-- Using the `scoped` attribute -->
<style scoped>
.button {
  border: none;
  border-radius: 2px;
}

.button-close {
  background-color: red;
}
</style>
```
```javascript
// Good
<template>
  <button :class="[$style.button, $style.buttonClose]">X</button>
</template>

<!-- Using CSS modules -->
<style module>
.button {
  border: none;
  border-radius: 2px;
}

.buttonClose {
  background-color: red;
}
</style>
```
```javascript
// Good and preffered!
<template>
  <button class="c-Button c-Button--close">X</button>
</template>

<!-- Using the BEM convention -->
<style>
.c-Button {
  border: none;
  border-radius: 2px;
}

.c-Button--close {
  background-color: red;
}
</style>
```

## [Component files](https://vuejs.org/v2/style-guide/#Component-files-strongly-recommended)
Whenever a build system is available to concatenate files, each component should be in its own file.
This helps you to more quickly find a component when you need to edit it or review how to use it.
```javascript
// Bad
Vue.component('TodoList', {
  // ...
})
Vue.component('TodoItem', {
  // ...
})
```
```
// Good
components/
|- TodoList.js
|- TodoItem.js

components/
|- TodoList.vue
|- TodoItem.vue
```
## [Single-file component filename casing](https://vuejs.org/v2/style-guide/#Single-file-component-filename-casing-strongly-recommended)
**Filenames of single-file components should either be always PascalCase or always kebab-case.**

PascalCase works best with autocompletion in code editors, as it’s consistent with how we reference components in JS(X) and templates, wherever possible. However, mixed case filenames can sometimes create issues on case-insensitive file systems, which is why kebab-case is also perfectly acceptable.
```
// Bad
components/
|- mycomponent.vue

components/
|- myComponent.vue
```
```
// Good
components/
|- MyComponent.vue

components/
|- my-component.vue
```

## [Base component names](https://vuejs.org/v2/style-guide/#Base-component-names-strongly-recommended)
Base components (a.k.a. presentational, dumb, or pure components) that apply app-specific styling and conventions should all begin with a specific prefix, such as `Base`, `App`, or `V`.
```
// Bad
components/
|- MyButton.vue
|- VueTable.vue
|- Icon.vue
```
```
// Good
components/
|- BaseButton.vue
|- BaseTable.vue
|- BaseIcon.vue

components/
|- AppButton.vue
|- AppTable.vue
|- AppIcon.vue

components/
|- VButton.vue
|- VTable.vue
|- VIcon.vue
```

## [Single-instance component names](https://vuejs.org/v2/style-guide/#Single-instance-component-names-strongly-recommended)
Components that should only ever have a single active instance should begin with the `The` prefix, to denote that there can be only one.

This does not mean the component is only used in a single page, but it will only be used once per page. These components never accept any props, since they are specific to your app, not their context within your app. If you find the need to add props, it’s a good indication that this is actually a reusable component that is only used once per page for now.
```
// Bad
components/
|- Heading.vue
|- MySidebar.vue
```
```
// Good
components/
|- TheHeading.vue
|- TheSidebar.vue
```

## [Tightly coupled component names](https://vuejs.org/v2/style-guide/#Tightly-coupled-component-names-strongly-recommended)
Child components that are tightly coupled with their parent should include the parent component name as a prefix.

If a component only makes sense in the context of a single parent component, that relationship should be evident in its name. Since editors typically organize files alphabetically, this also keeps these related files next to each other.
```
// Bad
components/
|- TodoList.vue
|- TodoItem.vue
|- TodoButton.vue

components/
|- SearchSidebar.vue
|- NavigationForSearchSidebar.vue
```
```
// Good
components/
|- TodoList.vue
|- TodoListItem.vue
|- TodoListItemButton.vue

components/
|- SearchSidebar.vue
|- SearchSidebarNavigation.vue
```

## [Order of words in component names](https://vuejs.org/v2/style-guide/#Order-of-words-in-component-names-strongly-recommended)
Component names should start with the highest-level (often most general) words and end with descriptive modifying words.
```
// Bad
components/
|- ClearSearchButton.vue
|- ExcludeFromSearchInput.vue
|- LaunchOnStartupCheckbox.vue
|- RunSearchButton.vue
|- SearchInput.vue
|- TermsCheckbox.vue
```
```
// Good
components/
|- SearchButtonClear.vue
|- SearchButtonRun.vue
|- SearchInputQuery.vue
|- SearchInputExcludeGlob.vue
|- SettingsCheckboxTerms.vue
|- SettingsCheckboxLaunchOnStartup.vue
```

## [Self-closing components](https://vuejs.org/v2/style-guide/#Self-closing-components-strongly-recommended)
**Components with no content should be self-closing in single-file components, string templates, and JSX - but never in DOM templates.**

Components that self-close communicate that they not only have no content but **are meant to have no content**. It’s the difference between a blank page in a book and one labeled “This page intentionally left blank.” Your code is also cleaner without the unnecessary closing tag.

Unfortunately, HTML doesn’t allow custom elements to be self-closing - only official “void” elements. That’s why the strategy is only possible when Vue’s template compiler can reach the template before the DOM, then serve the DOM spec-compliant HTML.
```HTML
// Bad
<!-- In single-file components, string templates, and JSX -->
<MyComponent></MyComponent>
<!-- In DOM templates -->
<my-component/>
```
```HTML
// Good
<!-- In single-file components, string templates, and JSX -->
<MyComponent/>
<!-- In DOM templates -->
<my-component></my-component>
```

## [Component name casing in templates](https://vuejs.org/v2/style-guide/#Component-name-casing-in-templates-strongly-recommended)
In most projects, component names should always be PascalCase in single-file components and string templates - but kebab-case in DOM templates.

PascalCase has a few advantages over kebab-case:

* Editors can autocomplete component names in templates because PascalCase is also used in JavaScript.
* `<MyComponent>` is more visually distinct from a single-word HTML element than `<my-component>`, because there are two character differences (the two capitals), rather than just one (a hyphen).
* If you use any non-Vue custom elements in your templates, such as a web component, PascalCase ensures that your Vue components remain distinctly visible.
Unfortunately, due to HTML’s case insensitivity, DOM templates must still use kebab-case.

Also note that if you’ve already invested heavily in kebab-case, consistency with HTML conventions and being able to use the same casing across all your projects may be more important than the advantages listed above. In those cases, using kebab-case everywhere is also acceptable.
```HTML
// Bad
<!-- In single-file components and string templates -->
<mycomponent/>
<!-- In single-file components and string templates -->
<myComponent/>
<!-- In DOM templates -->
<MyComponent></MyComponent>
```
```HTML
// Good
<!-- In single-file components and string templates -->
<MyComponent/>
<!-- In DOM templates -->
<my-component></my-component>
<!-- Everywhere -->
<my-component></my-component>
```