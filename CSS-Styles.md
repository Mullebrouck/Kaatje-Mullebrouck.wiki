**Border Radius**

Add's Rounded corners to corners

```css
border-radius: ...px; (all borders are the same)
border-radius: <top left> <top right> <bottom right> <bottom left> ;
```
```css
border-top-left-radius:  ;
border-top-right-radius:  ;
border-bottom-right-radius:  ;
border-bottom-left-radius:  ;
```
_To make it a circle use: `50%`_

**Box Shadow**

```css
.box {
  box-shadow: <inset> <offset -x> <offset-y> <blur-radius> <spread-radius> <color> ;
}
```
- `<inset>` = when not specified, you will get a drop shadow
- `<offset -x>` = shadow left and right
- `<offset -y>` = shadow up and down
- `<blur-radius>` = blur amount , gets bigger and lighter with larger value
- `<spread-radius>` = shadow expands or shrinks

Multiple box-shadows:

```css
.box {
  box-shadow:
    ..px ..px ..px #000, 
    inset ..px ..px ..px blue;
}
```
box-shadow <inset> <offset -x> <offset-y> <blur-radius> <spread-radius> <color> ;


**Text Shadow**

```css
.text {
  text-shadow: <offset -x> <offset-y> <blur-radius> <color> ;
}
```

**Box Sizing**

Margins, borders, padding and content.

Three different values for Box-Sizing:

- `box-sizing: content-box` just content width and Height (Default Value)
- `box-sizing: padding-box` Width and Height of Content and Padding
- `box-sizing: border-box` Width and Height of Content, Padding and Margin

**Multiple Backgrounds**
**Color**
**Opacity**
**Gradients**