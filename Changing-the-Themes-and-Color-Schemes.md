Additionally to choosing a color-scheme or theme it is also possible to change the style we have set easily with either our pre-defined CSS-variables or just by your CSS-Statements. This can be done by changing the application.css file of your JVx application or in your react application.

  ## 1. Themes

  ### Example
  As example/template file for themes I've added the [Basti-Theme](https://github.com/sibvisions/reactUI.styleexample/blob/main/src/basti.scss) of the reactUI to this project.

  ### Available CSS-Variables
  To find a list of all pre-defined CSS-variables you are able to change for themes, click [here](https://github.com/sibvisions/reactUI.styleexample/wiki/Themes-CSS%E2%80%90Variables)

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

  I've created an example theme, the [Basti_big.scss](https://github.com/sibvisions/reactUI.styleexample/blob/main/src/basti_big.scss). which is exclusive to this style-example. It features a bigger topbar and bigger paddings for some components.

  If you want to use the themes provided by the reactUI, you have to comment the basti_big import out in App.tsx or your selection will be overwritten!

  ## 2. Color-Schemes

  ### Example
  As example/template file for color-schemes I've added the [Default-scheme](https://github.com/sibvisions/reactUI.styleexample/blob/main/src/default.scss) of the reactUI to this project.

  ### Available CSS-Variables
  To find a list of all pre-defined CSS-variables you are able to change for color-schemes, click [here](https://github.com/sibvisions/reactUI.styleexample/wiki/Color-Schemes-CSS%E2%80%90Variables).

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

  I've created another example color-scheme, the [green-scheme.scss](https://github.com/sibvisions/reactUI.styleexample/blob/main/src/green-scheme.scss). which is exclusive to this style-example. 

  If you want to use the color-schemes provided by the reactUI, you have to comment the green-scheme import out in App.tsx or your selection will be overwritten!