# ReactUI style example

This is an example application for [reactUI](https://github.com/sibvisions/reactUI). It showcases the built-in reactUI themes and coloring schemes and how a developer is able to insert their own or edit the current modes.

This example uses the reactUI as library to show the different possible styles.

# Style Hirarchy
[Here is some information](./src//readme-files//style-hirarchy/README.md) which will show you how the style hirarchy is set in ReactUI.

# Setting the Theme and Coloring Scheme
[Here is some information](https://github.com/sibvisions/reactUI.styleexample/wiki/Setting-the-Theme-and-Coloring-Scheme) on how to set your own theme and color scheme.

# Showcase
[Here](https://github.com/sibvisions/reactUI.styleexample/wiki/Showcase) you can find some screenshots of the already existing Themes and Color-Schemes.

# Changing the Themes and Color-Schemes
  
Additionally to choosing a color-scheme or theme it is also possible to change the style we have set easily with either our pre-defined CSS-variables or just by your CSS-Statements. This can be done by changing the application.css file of your JVx application or in your react application.

## 1. Themes

### Example
As example/template file for themes I've added the [Basti-Theme](src/basti.scss) of the reactUI to this project.

### Available CSS-Variables
To find a list of all pre-defined CSS-variables you are able to change for themes, click [here](src/readme-files/css-variables/themes)

### Changing the Theme with application.css
By changing the "application.css" file of the JVx-application it is also possible to change the styles of the reactUI client. You can either change the pre-defined CSS-variables mentioned earlier or via CSS selectors

```css
  :root {
    --button-padding: 1rem 1.5rem;
  }

  .p-inputtext {
      padding: 5px 5px;
  }
```

### Add a CSS/SCSS File to your project
Naturally you can also change the style by using your own CSS/SCSS files. Here you can also overwrite our CSS-variables or use your own selectors.

I've created an example theme, the [Basti_big.scss](src/basti_big.scss). which is exclusive to this style-example. It features a bigger topbar and bigger paddings for some components.

If you want to use the themes provided by the reactUI, you have to comment the basti_big import out in App.tsx or your selection will be overwritten!

## 2. Color-Schemes

### Example
As example/template file for color-schemes I've added the [Default-scheme](src/default.scss) of the reactUI to this project.

### Available CSS-Variables
To find a list of all pre-defined CSS-variables you are able to change for color-schemes, click [here](src/readme-files/css-variables/color-schemes).

### Changing the Color-Scheme with application.css
By changing the "application.css" file of the JVx-application it is also possible to change the styles of the reactUI client. You can either change the pre-defined CSS-variables mentioned earlier or via CSS selectors

  ```css
  :root {
    --topbar-background: green;
  }

  .logo-background {
    background-color: orange;
  }
```

### Add a CSS/SCSS File to your project
Naturally you can also change the style by using your own CSS/SCSS files. Here you can also overwrite our CSS-variables or use your own selectors.

I've created another example color-scheme, the [green-scheme.scss](src/green-scheme.scss). which is exclusive to this style-example. 

If you want to use the color-schemes provided by the reactUI, you have to comment the green-scheme import out in App.tsx or your selection will be overwritten!