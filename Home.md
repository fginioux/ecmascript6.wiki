### Présentation générale : 
- ECMA script ???
- ECMA Script 5 : quel était les pb ?
- ECMA Script 6 : qui, quand, quoi ?

### Principales nouveautés : 
- POO avec Classe et héritage pris en compte ;
  - Exemple de base ;
  - Extends pour des classes JS mais aussi des éléments de DOM : ex. 
- Modules : the client side
  - Ref. : http://www.2ality.com/2014/09/es6-modules-final.html
- Promesses : paroles... paroles
  - Ref. : http://www.2ality.com/2014/10/es6-promises-api.html
- Iterators & generators
  - Ref. : http://www.2ality.com/2013/06/iterators-generators.html
  - Ref. : http://www.2ality.com/2014/08/formatting-generator-asterisk.html
  - Ref. : http://odetocode.com/blogs/scott/archive/2015/02/16/generators-in-ecmascript-6.aspx
  - Ref. : https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators
- Variables, constantes, fonctions et scope : let it be !
  - Ref. : http://www.2ality.com/2015/02/es6-scoping.html
  - Ref. : 
```js
<script>
/**
* @description 
* Function with default explicitly declared parameters
**/
let myFunctionWithDefaultParameters = function(a = true, b = 114){
  console.log(a, b);
};

myFunctionWithDefaultParameters(false, 1);
// output
-> false, 1
myFunctionWithDefaultParameters();
// output
-> true, 114
</script>
```
- Executer du code : 
  - Méthode : inclure les deux librairies suivantes
```js
<script src="https://traceur-compiler.googlecode.com/git/bin/traceur.js"></script>
<script src="https://traceur-compiler.googlecode.com/git/src/bootstrap.js"></script>
<script type="text/traceur">
// insert ES6 code
let firstName = 'John';
let lastName = 'Doe';
let anonymous = { firstName, lastName };
console.log(anonymous);
//output
Object {firstName: "john", lastName: "Doe"}
</script>
```
