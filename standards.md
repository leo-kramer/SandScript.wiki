# Code Standards 📝

## Formatter & Linter
### Prettier
Since all of our team uses the formatter _Prettier_ we decided to continue using this formatter. We agreed upon the following settings for _Prettier_:
- No `;` after a line of code
- A tab will be 4 spaces.
- `'` will be used as our quotation mark.

### ESLint
Since all of our team uses the linter _ESLint_ we decided to continue using this linter.

## Other Agreements
The following agreements were also made to keep the overall code structure similar:
- JavaScript variables will be written via camelcase (i.e. homePage). With HTML and CSS we will use hyphens (i.e. home-page).
``` javascript
.myButton {} /* camelCase */
```
- In HTML section the page via the various feature within it and give all of those sections a class.
- As styling coding language we will use CSS.
- The CSS file will be structured by variables, general styling, page specific styling, section of a page specific styling (all of the styling will be applied in order of as you look at the page, so from top to bottom).
- Avoid classes and id's as much as possible, if it is necessary prioritise classes over id's.
- Comments that title which section of the app is being styled will be done as followed:
``` CSS
/* ====================
TITLE
==================== */
```
- CSS class will have hyphens when needed
```CSS
.my-button {} /* hyphens */
```
- In JavaScript use `async` for asynchronous programming.