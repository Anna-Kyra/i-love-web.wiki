## Svelte tutorials

### Your first component
```html
<script>
	let name = 'Anna-Kyra'
</script>

<h1>Hello {name}!</h1>
```
> Je kan zo variabelen geven

### HTML tags
```html
<script>
	let string = `this string contains some <strong>HTML!!!</strong>`;
</script>

<p>{@html string}</p>
```
> Als je een markdown/richtext hebt moet je een {@html ...} gebruiken om geen < of > te hebben in je text.

### State
```js
	let count = $state(0);

	function increment() {
		// TODO implement
		count += 1
	}
```
> Om variabelen enzo te kunnen veranderen moet je default getal in een $state(0) staan.

### Deep state
State werkt niet alleen met reassignments zoals hierboven, maar ook met mutations.
```js
	let numbers = $state([1, 2, 3, 4]);

	function addNumber() {
		// TODO implement
		numbers[numbers.length] = numbers.length + 1
	}
```
> dat doe je op deze manier ^^
```js
	function addNumber() {
		// TODO implement
		numbers.push(numbers.length + 1)
	}
```
> zo schrijf je het korter op met push()

### Derived state
Volgens mij is de $derived eens soort const van de $state af. Dus de $state kan de value veranderen maar de $derived blijft het zelfde, maar veranderd van de $state af dus hij veranderd wel, maar in de variabelen wordt er niet iets zelf veranderd. 

```js
	let numbers = $state([1, 2, 3, 4]);
	let total = $derived(numbers.reduce((total, numbers) => total + numbers, 0));

	function addNumber() {
		numbers.push(numbers.length + 1);
	}
```
> voorbeeld van een $derived totaal van $state numbers


