We are moving our LESS codebase to a styled-component approach with Aphrodite.

Styled components allow us to have a more consistent style. This way you can
inject only the exact styles needed for the render into the DOM.

## things you should know about Aphrodite

Styles turns to be plain JS objects, so this:

```css
.parent {
  background-color: red;
  color: white;
}
```

becomes this:

```js
parent: {
  backgroundColor: 'red',
  color: 'white'
}
```

Notice that value is set as a string, and CSS properties are treated as default object properties.

## CSS and Stylesheet

The two most common functions you'll need to refactor a component to Aphrodite are `CSS` and `Stylesheet`.

`Stylesheet` allows you to create your styles while `css()` is what Aphrodite looks to render the style you created.

A simple Aphrodite implementation would be similar to the below:

```jsx
const {StyleSheet, css} = require('aphrodite')

...

render () {
  return <a className={css(styles.orangeLink)} href='https://brave.com' />
}

...

const styles = StyleSheet.create({
  orangeLink: {
    color: 'orange',
    textDecoration: 'underline'
  }
})
```

## Refactor time

The first thing you should look before starting your refactor is which classes does the component requires. We currently use `classSet` module (`cx`)
 to apply style classes. `cx` allows us to dynamically set a given class, for example:


```jsx
const cx = require('../lib/classSet')

...

render () {
  return <div className{cx({
    tabArea: true, // component will always have tabArea class
    isDragging: this.isDragging // if isDragging is true, apply that class. 
  })} />
}
```

This is a good first step to check which styles you will need to refactor. The above example would be converted to Aphrodite in the following way:

```jsx
const {StyleSheet, css} = require('aphrodite')

...

render () {
  <div className={css(
  styles.tabArea, // component will always have tabArea class
  this.isDragging && styles.isDragging // style for isDragging will only be called if condition is true
  )}
}

const styles = StyleSheet.create({
  tabArea: {
    // ... tabArea styles here
  },
  isDragging: {
    // ... isDragging styles here
  }
})
```

While refactoring please bear in mind to avoid using hardcoded values (width, height, size, etc) and consider to import from `globalStyles` as far as possible.

If your style is conditional and has more than one condition, consider putting them in a constant to make it clearer/more readable:

```
// Bad
className={css(this.navBar && this.braveLogo && styles.braveLogoImage)}
```

```
// Good
const navBarBraveLogo = this.navBar && this.braveLogo
className={css(navBarBraveLogo && styles.braveLogoImage)}
```

Also, please search `commonStyles` for the styles you are going to specify. If they were already specified, please import them from it like this way:

```jsx

const commonStyles = require('./styles/commonStyles')

<button
  className={
  css(
    commonStyles.browserButton
    ...
    )
  }
/>
```


## Thinking different with Aphrodite

While refactoring to Aphrodite, there are some things you should consider:

### 1. Declared class names changes after rendering

If you have a component with class `.tab`, Aphrodite will change its name to something else that makes sense to Aphrodite itself. It's an important thing to know if you plan to test a new component, you can't rely on class names. In this case, you'll need to create a custom property, like `data-test-id='tab'` to make your assertions.

### 2. No support for pre-generated classes and Aphrodite classes on the same component

If your component has an already made class (such as fontAwesome icons), you can't mix them together, like:

```jsx
<span className={css(styles.yourRefactoredStyle, 'fa fa-user')} />
```

That's because Aphrodite concatenates all classes so it can know which class should take precedence since by default it sets as `!important` all classes you generate.


**Solution:** Add a new element to host your pre-built class:

```jsx
<span className={css(styles.yourRefactoredStyle)}>
  <span className='fa fa-user' />
</span>
```

### 3. Pseudo-state

Aphrodite works ok with pseudo-states like `:hover`, `:active`, `:visited`. Unlike other attributes, pseudo-states are treated as strings (quoted):

```js
component: {
  background: 'grey',

  ':hover': {
    background: 'orange'
  }
}
```

### 4. No support for descendant selection of pseudo-state

If your element depends on pseudo-states from parent classes, they'll not work. Consider the below example in LESS:

```less
.closeIcon {
  opacity: 0; // Hide closeIcon by default
}

.tab {
  &:hover {
    .closeIcon {
      opacity: 1; // If mouse is hovering tab, show close icon
    }
  }
}
```

A way to solve that problem is to manually set a state for the hover state using `onMouseEnter` and `onMouseLeave` events, which will take a considerable extra step but will ensure that even the hover state can be tested, which is a good thing that Aphrodite API forces that pattern.

## How can I decide if style should be attached to component / separate file

If the component is small enough (example: publisherToggle button), you're encouraged to display component style on the same file as the component itself. If a given component has too many styles (such as tab) and isn't too dynamic (need properties generated at component level), it's ok to have its own file separated.

For more information regarding Aphrodite, check their (awesome) docs:

https://github.com/Khan/aphrodite