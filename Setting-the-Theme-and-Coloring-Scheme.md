Setting the theme, coloring scheme and design is possible by choosing an existing theme/color-scheme or creating your own and putting it into the public folder.

  **Available themes:** 
  - basti
  - basti_small
  - basti_mobile 
    
  **Available color-schemes:** 
  - default
  - dark
  - orange
  - blue

## Setting the Color-Scheme or Theme when using ReactUI as library

### Using already existing Files
Per default the "default" color scheme and "basti" theme are being used by the ReactUI, if you want to change it up you can pass the already existing ones as "colorScheme" or "theme" property to the ReactUI component.

```typescript
<ReactUI colorScheme="blue" theme="basti_small" />
```

### Setting by Creating own Files

First create your own theme/color-scheme/design which is described later on. Then put it in your public folder, it is important to put it into a "themes" respectively "color-schemes" or "design" folder. Also the color-schemes files have to be named like "xxx-scheme.css".

If you want to replace the default theme and color-scheme pass the colorScheme and theme property and the name of your file(s) as value.

```typescript
<ReactUI colorScheme="custom-scheme" theme="custom-theme" />
```

If you want to add the css files to the head extra. Use the API functions `addCSSToHeadAfter` and `addCSSToHeadBefore` depending on whether you want your files to overwrite the existing css or not. These funtions need the path to the file as parameter.

## Setting the Color-Scheme or Theme via URL

It is also possible to set your available Color-Schemes and Themes by adding parameters to your URL when launching the reactUI here is an Example:

http://localhost:3000/?language=de&appName=vxdemo&colorScheme=dark&theme=basti&baseUrl=http%3A%2F%2Flocalhost%3A80%2Fservices%2Fmobile/#

In this URL the `colorScheme` and `theme` parameters have been set to the desired values.

## Setting the Color-Scheme or Theme in the mobile.xml

In your `mobile.xml` file of your JVx application you can set the following properties like this:
`<Mobile.theme>basti</Mobile.theme>`
`<Mobile.colorScheme>default</Mobile.colorScheme>`