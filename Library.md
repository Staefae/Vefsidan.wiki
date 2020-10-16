# Librarys
___
## Vue.js
Pælingin er að gera vefsíðuna single-page, auðvitað er hægt að gera það í plain javascript en til að einfalda single-page pælinguna þá getur Vue.js einfaldað pælinguna verulega, vegna þess að vue.js getur switch'að síðum sem eru gerð í javascript án þess að reload'a (routing). Ef þú hefur áhuga á að skoða þetta bettur þá er þetta linkurinn [hér](https://vuejs.org/v2/guide/)

___

## materialize.css/js
Við völdum að nota materialize því það inniheldur allt og meira af því sem við þurfum fyrir útlitið,
það inniheldur cards og icons og meira. Og það er líka einfalt og þægilegt til að læra á.Ef þú hefur áhuga á að skoða þetta bettur þá er þetta linkurinn [hér](https://materializecss.com/)

___

## Mathjs
Mathjs er gott library til að hjálpa með reikninga og upsettningu þeirra það eru alskonar missmunandi rikningar í því og einfald að rikan eitthvað sem byrjar á "f(x) = " og líka setja eitthverja tölur í staðin fyrir eitthvern staf. Ef þú hefur áhuga á að skoða þetta bettur þá er þetta linkurinn [hér](https://mathjs.org/docs/index.html)

```javascript
// basic of Mathjs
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