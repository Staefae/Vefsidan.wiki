# Librarys
___
## Vue.js
Pælingin er að gera vefsíðuna single-page, auðvitað er hægt að gera það í plain javascript en til að einfalda single-page pælinguna þá getur Vue.js einfaldað pælinguna verulega, vegna þess að vue.js getur switch'að síðum sem eru gerð í javascript án þess að reload'a (routing). Ef þú hefur áhuga á að skoða þetta bettur þá er þetta linkurinn [hér](https://vuejs.org/v2/guide/)

### basic example
```html
<div id="example">
  <p>Original message: "{{ message }}"</p>
  <p>Computed reversed message: "{{ reversedMessage }}"</p>
</div>
```

```js
var vm = new Vue({
  el: '#example',
  data: {
    message: 'Hello'
  },
  computed: {
    // a computed getter
    reversedMessage: function () {
      // `this` points to the vm instance
      return this.message.split('').reverse().join('')
    }
  }
})
```
### Result:
```
Original message: "Hello"
Computed reversed message: "olleh"
```

___

## materialize.css/js
Við völdum að nota materialize því það inniheldur allt og meira af því sem við þurfum fyrir útlitið,
það inniheldur cards og icons og meira. Og það er líka einfalt og þægilegt til að læra á.Ef þú hefur áhuga á að skoða þetta bettur þá er þetta linkurinn [hér](https://materializecss.com/)

### basic example
```html
<div class="card">
  <div class="card-image waves-effect waves-block waves-light">
    <img class="activator" src="images/office.jpg">
  </div>
  <div class="card-content">
    <span class="card-title activator grey-text text-darken-4">Card Title<i class="material-icons right">more_vert</i></span>
    <p><a href="#">This is a link</a></p>
  </div>
  <div class="card-reveal">
    <span class="card-title grey-text text-darken-4">Card Title<i class="material-icons right">close</i></span>
    <p>Here is some more information about this product that is only revealed once clicked on.</p>
  </div>
</div>
```
![card](https://media.discordapp.net/attachments/626442010060128257/766664995672948746/unknown.png)

___

## Mathjs
Mathjs er gott library til að hjálpa með reikninga og upsettningu þeirra það eru alskonar missmunandi rikningar í því og einfald að rikan eitthvað sem byrjar á "f(x) = " og líka setja eitthverja tölur í staðin fyrir eitthvern staf. Ef þú hefur áhuga á að skoða þetta bettur þá er þetta linkurinn [hér](https://mathjs.org/docs/index.html)

### basic example
```javascript
// functions and constants
console.log('functions and constants')
print(math.round(math.e, 3)) // 2.718
print(math.atan2(3, -3) / math.pi) // 0.75
print(math.log(10000, 10)) // 4
print(math.sqrt(-4)) // 2i
print(math.pow([[-1, 2], [3, 1]], 2)) // [[7, 0], [0, 7]]
print(math.derivative('x^2 + x', 'x')) // 2 * x + 1
console.log()

// expressions
console.log('expressions')
print(math.evaluate('1.2 * (2 + 4.5)')) // 7.8
print(math.evaluate('12.7 cm to inch')) // 5 inch
print(math.evaluate('sin(45 deg) ^ 2')) // 0.5
print(math.evaluate('9 / 3 + 2i')) // 3 + 2i
print(math.evaluate('det([-1, 2; 3, 1])')) // -7
console.log()

// chained operations
console.log('chained operations')
const a = math.chain(3)
  .add(4)
  .multiply(2)
  .done()
print(a) // 14
console.log()
```

## Fleiri librarys
1. MathJax
2. MathQuill