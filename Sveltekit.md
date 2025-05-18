## Svelte tutorials

## Basic Svelte
### Introduction
#### **Your first component:**
```html
<script>
	let name = 'Anna-Kyra'
</script>

<h1>Hello {name}!</h1>
```
> Je kan zo variabelen geven

#### **HTML tags:**
```html
<script>
	let string = `this string contains some <strong>HTML!!!</strong>`;
</script>

<p>{@html string}</p>
```
> Als je een markdown/richtext hebt moet je een {@html ...} gebruiken om geen < of > te hebben in je text.

### Reactivity
#### **State:**
```js
	let count = $state(0);

	function increment() {
		// TODO implement
		count += 1
	}
```
> Om variabelen enzo te kunnen veranderen moet je default getal in een `$state(0)` staan.

#### **Deep state:**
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

#### **Derived state:**
Volgens mij is de `$derived` eens soort const van de `$state` af. Dus de $state kan de value veranderen maar de `$derived` blijft het zelfde, maar veranderd van de `$state` af dus hij veranderd wel, maar in de variabelen wordt er niet iets zelf veranderd. 

```js
	let numbers = $state([1, 2, 3, 4]);
	let total = $derived(numbers.reduce((total, numbers) => total + numbers, 0));

	function addNumber() {
		numbers.push(numbers.length + 1);
	}
```
> voorbeeld van een `$derived` totaal van $state numbers

#### **Inspecting state:**
```js
console.log($state.snapshot(numbers));
```
> Als je een variabelen die reactive is met $state wilt console.log doen, werkt dat niet omdat die niet weet wat die moet ophalen.
Je moet hiervoor een `$state.snapshot(..)` gebruiken, dan kan je het wel zien.


```js
	let numbers = $state([1, 2, 3, 4]);
	let total = $derived(numbers.reduce((t, n) => t + n, 0));

	function addNumber() {
		numbers.push(numbers.length + 1);
	}
	$inspect(numbers)
```
> Je kan het ook sneller met `$inspect` doen ipv console.log, dit moet dan wel uit de function staan

> ![image](https://github.com/user-attachments/assets/6a69867a-3c11-4c08-856f-247b9e36c0b1)

>Met $inspect krijg je ook de initial en de geupdate versie aangegeven.

```js
$inspect(numbers).with(console.trace)
```
> Je kan ook wat je ophaalt customizen. Hier is een voorbeeld daarvan^^

#### **Effect:**
State is alleen reactive als iets react to it, anders is het gewoon een variabele.

Het gene dat react dat noem je een effect. 
!! Het is niet goed om `$effect` te gebruiken of vaak te gebruiken. Het is beter om de side effects in een event handler te zetten

```html
<script>
	let elapsed = $state(0);
	let interval = $state(1000);

	$effect(() => {
		setInterval(() => {
			elapsed += 1
		}, interval)
	})
</script>

<button onclick={() => interval /= 2}>speed up</button>
<button onclick={() => interval *= 2}>slow down</button>

<p>elapsed: {elapsed}</p>
```
> als de speed up button wordt gedrukt dan speed de elapsed vaker. er is nog geen return dus de slow down button werkt niet, want er moet een cleanup function worden gebruikt.
```js
	$effect(() => {
		const id = setInterval(() => {
			elapsed += 1
		}, interval)

		return () => {
			clearInterval(id)
		}
	})
```
> met de return function dan wordt de function gecleaned

#### **Universal reactivity:**
Je kan alleen `$state` gebruiken in .svelte files en niet in gewone .js files.

### Props
#### **Declaring props:**
```html
<script>
	import Nested from './Nested.svelte';
</script>

<Nested answer={42} />
```
```html
<script>
	let { answer } = $props();
</script>

<p>The answer is {answer}</p>
```
> dus als je data wil geven aan de kinderen moet je `$props()` gebruiken. In svelte 4 was dat <slot />

**Default values:**
```js
	let { answer = 'iets' } = $props();
```
> zo voeg je een default toe

#### **Spread props:**
```html
<PackageInfo {...pkg}/>
```
> Dis is het zelfde als:
```html
<PackageInfo
	version={pkg.version}
	description={pkg.description}
	website={pkg.website}
/>
```
> Dit maar dan korter geschreven, dit noem je een spread props
```js
	const pkg = {
		name: 'svelte',
		version: 5,
		description: 'blazing fast',
		website: 'https://svelte.dev'
	};
```
> Dit is wat er in de tekst als properties is geschreven

### Logic
#### **If blocks:**
```html
{#if count > 10}
	<p>{count} is greater than 10</p>
{/if}
```
> Zo kan je if blocks in html met svelte gebruiken

#### **Else blocks:**
Net als bij javascript heeft een if block ook een else block:
```html
{#if count > 10}
	<p>{count} is greater than 10</p>
{:else}
	<p>{count} is between 0 and 10</p>
{/if}
```
> `{#...}` opens een blokc, `{/...}` sluit een block en `{:...}` contineus een block.

#### **Else-if blocks:**
```html
{#if count > 10}
	<p>{count} is greater than 10</p>
{:else if count < 5}
	<p> {count} is less than 5 </p>
{:else}
	<p>{count} is between 5 and 10</p>
{/if}
```
> zo kan je een esle if block gebruiken voor meer stappen.

#### **Each blocks:**
```html
	{#each colors as color}
		<button
			style="background: {color}"
			aria-label={color}
			aria-current={selected === color}
			onclick={() => selected = color}
			></button>
	{/each}
```
> dit is een voorbeeld van hoe jee een for each block gebruikt.
```html
	{#each colors as color, i}
		<button
			style="background: {color}"
			aria-label={color}
			aria-current={selected === color}
			onclick={() => selected = color}
			>{i + 1}</button>
	{/each}
```
> Je kan hierbij ook de index mee geven dan ziet het er zo uit:
> ![image](https://github.com/user-attachments/assets/4f3f458e-4b83-4984-98d7-befef368fa3e)

#### **Keyed each blocks:**
Als iets een constant is in een component en het werkt mee met een dynamic $prop als je ze wilt clearen/deleten dan blijft de constant op de zelfde plaatst staan/ het veranderd. 
Hiervoor kan je de const een $derived maken, omdat dat het antwoord is net als bij de vorige oefening.
```js 
const emoji = $derived(emojis[name]);
```
> Hierbij remove je de laatste en update je de rest.

Omdat het in een for each loop zit is het beter om de hele eerste component. Dit doe je met behulp van een unique key.
```html
{#each things as thing (thing.id)}
	<Thing name={thing.name} />
{/each}
```

#### **Await blocks:**
```html
{#await promise}
	<p>...rolling</p>
{:then number}
	<p>you rolled a {number}</p>
{:catch error}
	<p>{error.message}</p>
{/await}
```
> Als je moet wachten op data kan je een loading state maken op deze manier. de awiat is de loading state, de then is wat je meebrengt als de functie is uitgevoerd, de catch is als er een error ontstaat.

```html
{#await promise then number}
 <p>je gooit een {number}</p>
{/await}
```
> Als je weet dat er geen error komt met de code en je geen loading state hoeft kan je het ook op deze manier doen^^

### Events
#### **DOM events:**
Je kan luisteren naar elke DOM event (zoals click of pointermove) met en `on<name>` function:
```html
<script>
	let m = $state({ x: 0, y: 0 });

	function onpointermove(event) {
		m.x = event.clientX;
		m.y = event.clientY;
	}
</script>

<div onpointermove={onpointermove}>
	The pointer is at {Math.round(m.x)} x {Math.round(m.y)}
</div>
```
> dus je kan de functie zo meegeven aan het element

`{onpointermove}`
> Kan ook zo geschreven worden als het dezelfde naam heeft

#### **Inline handlers:**
```html
<div onpointermove={(event) => {
		m.x = event.clientX;
		m.y = event.clientY;
	}}>
	The pointer is at {Math.round(m.x)} x {Math.round(m.y)}
</div>
```
> Je kan ook event handlers inline plaatsen ipv in het script

#### **Capturing:**
Event bubbling: als je een event listener op de parent element zet en de user klikt op de child element
Bubbling: Eerst roept het de child uit wat zijn function is een het bubbelt verder naar de parent. Dus de child eerst dan de parent.

```html
<div onkeydown={(e) => alert(`<div> ${e.key}`)} role="presentation">
	<input onkeydown={(e) => alert(`<input> ${e.key}`)} />
</div>
```
> Met deze functie krijg je eerst een alert van de input (child) en daarna van de div (parent) via het bubble patroon.
Als je het andersom wilt hebben moet je capture achter de event name scrijven:

```html
<div onkeydown={(e) => alert(`<div> ${e.key}`)} role="presentation">
	<input onkeydown={(e) => alert(`<input> ${e.key}`)} />
</div>
```
> Nu krijg je eerder een alert van de parent en daarna de child

#### **Component events:**
Je kan event handlers geven voor components zoals elke andere prop.
```html
<script>
	let { increment, decrement } = $props();
</script>

<button onclick={decrement}>-1</button>
<button onclick={increment}>+1</button>
```
> Dit in de component

```html
<Stepper 
	increment={() => value +=1}
	decrement={() => value -= 1}
/>
```
> Zo geef je het mee

#### **Spreading events:**
Je kan eventhandlers ook mee geven als een spread event handler in het component. 
```html
<script>
	let props = $props();
</script>

<button {...props}>
	Push
</button>
```
> Dus dit is in het component en hier geeft niet alle info van de pagina in een props. Door het spreaden hoef je niet alles mee te geven.
```html
<script>
	import BigRedButton from './BigRedButton.svelte';
	import horn from './horn.mp3';

	const audio = new Audio();
	audio.src = horn;

	function honk() {
		audio.load();
		audio.play();
	}
</script>

<BigRedButton onclick={honk} />
```
> Dit zit in de app.svelte en hier wordt de functie meegegeven die in het component als $props wordt meegenomen. Dus de functie wordt in de app.svelte gedaan en omdat de props in de component gespread is hoef je bij dee let props niet aan te geven wat je meeneemt. Dus het gebruikt van {honk} wordt automatisch gedaan.

### Bindings
#### **Text inputs:**
De data flow van Svelte is van boven naar beneden. Hierbij wordt bedoelt dat een parent properties kan zetten op een child component en niet andersom. 
Soms wil je die regel verbreken.
```html
<script>
	let name = $state('world');
</script>

<input bind:value={name} />

<h1>Hello {name}!</h1> 
```
> Met `bind:` kan je dat veranderen. Dit maakt de attribute van de element interactive. Omdat de name variable een `$state` heeft kan het default woord 'world' veranderd worden, is dynamisch.

#### **Numeric inputs:**
```html
<script>
	let a = $state(1);
	let b = $state(2);
</script>

<label>
	<input type="number" bind:value={a} min="0" max="10" />
	<input type="range" bind:value={a} min="0" max="10" />
</label>

<label>
	<input type="number" bind:value={b} min="0" max="10" />
	<input type="range" bind:value={b} min="0" max="10" />
</label>

<p>{a} + {b} = {a + b}</p>
```
> hierbij is nog een voorbeeld om bind: te gaan gebruiken. Dus `bind:` werkt als je een variable die reactive dus een `$state()` hebt waarmee je wilt interacten. Bijvoorbeeld met een input veld. Dus `bind:` heeft een variabelen in zig die moet reageren met het element waar het attribute in zit.

#### **Checkbox inputs:**
```html
<script>
	let yes = $state(false);
</script>

<input type="checkbox" bind:checked={yes} />
```
> Checkbox is een boolean en dat zit niet bij de value atttribute maar bij de checked attribute. Dus hier is de checked attribute dynamisch en moet worden gebind om met de yes met een $state(false) te interacten.

#### **Select bindings:**
```html
	<select
		bind:value={selected}
		onchange={() => (answer = '')}
	>
```
> bij de `selected` tag werkt de `bind:` ook bij value

```html
<p>
	selected question {selected
		? selected.id
		: '[waiting...]'}
</p>
```
> je kan met een event handler ook zo een if/else statement maken!!

#### **Group inputs:**
Als je meerdere radio boxes of checkboxes hebt als input dat kan je ook een bind:group maken.
```html
		<input
			type="radio"
			name="scoops"
			value={number}
			bind:group={scoops}
		/>
```
> dus dit is een radio button die in een for each look zit die dezelfde variable moet krijgen als derest van de for each loop.

```html
{#if flavours.length === 0}
	<p>Please select at least one flavour</p>
{:else if flavours.length > scoops}
	<p>Can't order more flavours than scoops!</p>
{:else}
	<p>
		You ordered {scoops} {scoops === 1 ? 'scoop' : 'scoops'}
		of {formatter.format(flavours)}
	</p>
{/if}
```
> dit is de output daarvan

#### **Selected multiple:**
```html
{#each ['cookies and cream', 'mint choc chip', 'raspberry ripple'] as flavour}
	<label>
		<input
			type="checkbox"
			name="flavours"
			value={flavour}
			bind:group={flavours}
		/>

		{flavour}
	</label>
{/each}
```
> in plaats van meerdere checkboxes zo^^, kan je ook een select tag gebruiken:

```html
<select multiple bind:value={flavours}>
	{#each ['cookies and cream', 'mint choc chip', 'raspberry ripple'] as flavour}
		<option>{flavour}</option>
	{/each}
</select>
```
> Om meerdere dingen te kunnen kiezen kan je `<select multiple>` gebruiken. !! Hierbij moet je wel shift of ctrl gebruiken om meer te kunnen selecteren

#### **Textarea inputs:**
```html
<script>
	import { marked } from 'marked';

	let value = $state(`Some words are *italic*, some are **bold**\n\n- lists\n- are\n- cool`);
</script>

<textarea bind:value={value}></textarea>
```
> Bij textareas werkt het ook bij de value
```html
<textarea bind:value></textarea>
```
> Als de namen hetzelfde zijn dan kan je het ook schrijven

### Classes and styles
#### **The class attribute:**
```html
	<button
		class="card {flipped ? 'flipped' : ''}"
		onclick={() => flipped = !flipped}
	>
```
> Met een class kan je een if statement maken op een button

Dit kan je ook korter opschrijven. Svelte maakt het mogenlijk om een object of array te passen converten naar een string (iemand die clsx op git heeft dat mogenlijk gemaakt).

```html
	<button
		class={["card", {flipped}]}
		onclick={() => flipped = !flipped}
	>
```
> Op deze manier wordt de `"card"` class altijd meegenomen en als de `{flipped}` class true is wordt die ook meegenomen. 
!! Het is nu een array dus moet in de [] haakjes. In de haakjes bij card als je spatie doet kan je meerdere default classes meegeven.

#### **The style directive:**

```html
<button
	class="card"
	style="transform: {flipped ? 'rotateY(0)' : ''}; --bg-1: palegoldenrod; --bg-2: black; --bg-3: goldenrod"
	onclick={() => flipped = !flipped}
>
```
> Als je meerdere styles meegeeft inline kan dat minder overzichtelijk eruit zien.

```html
<button
	class="card"
	style:transform={flipped ? 'rotateY(0)' : ''}
	style:--bg-1="palegoldenrod"
	style:--bg-2="black"
	style:--bg-3="goldenrod"
	onclick={() => flipped = !flipped}
>
```
> Met Svelte kan je de inline style attribute zo onderelkaar zetten

#### **Component styles:**
```html
	.boxes :global(.box:nth-child(1)) {
		background-color: red;
	}
```
> zo gebruik je `:global` maar niet gebruiken want dat veranderd alles door de global en is het niet meer alleen voor de component style.

```css
	.box {
		background-color: var(--color, #ddd);
	}
```
> Je kan css properties gebruiken door components heen. (je kan ook een default meegeven aan de css property)

```html
	<Box --color="red"/>
```
> Op deze manier geef je het mee aan de component als output in bijvoorbeeld de app.svelte.

```html
<svelte-css-wrapper style="display: contents; --color: red;">
	<!-- contents -->
</svelte-css-wrapper>
```
> Zo werkt het dan achter de schermen

### Actions
#### **The use derived:**
Actions zijn handig voor de volgende dingen voor de element:
- Interfacing met third-party libararies
- lazy-loaded images
- Tooltips
- Toevoegen van custom event handlers

Je kan trapfocus gebruiken voor bijvoorbeeld een menu waarin je verder moet tabben wanneer er meer opties zijn. 

```js
import { trapFocus } from './actions.svelte.js'
```

```html
<div class="menu"  use:trapFocus>
```

> Deze is ook echt makkelijk, je hoeft alleen de trapFocus te installeren en use:trapFocus in je parent tag te zetten ✨

```js
$effect(() => {
		focusable()[0]?.focus();
		node.addEventListener('keydown', handleKeydown);

		return () => {
			node.removeEventListener('keydown', handleKeydown);
			previous?.focus();
		};
	});
```
> Met alleen de trapFocus is het niet echt trapped in het menu dat je alleen door het menu kan tabben maar nu kan je overaly doorheen tabben. Met deze effect function zorgt ervoor dat je als je door het menu doorheen bent getabbed dat je weer terug naar het begin van het menu gaat.

#### **Adding Parameters:**
Tippy is een handige library waarmee je makkelijk een tooltip kan maken: https://atomiks.github.io/tippyjs/

import tippy from 'tippy.js';
> Zo importeer je hem in svelte

```js
	function tooltip(node, fn) {
		$effect(() => {
			const tooltip = tippy(node, fn());

			return tooltip.destroy;
		});
	}
```
```html
<button use:tooltip={() => ({ content })}>
```
> Je kan de tooltip zo gebruiken als je dynamische content wilt gebruiken in de tooltip

### Transitions
#### **The transition directive**
```js
import { fade } from 'svelte/transition'
```
```html
<p transition:fade>
```
> Als elements uit de DOM weggaan of weer terug komen kan je makkelijk een transition aan toevoegen op deze manier.

#### **Adding parameters:**
```js
import { fly } from 'svelte/transition';
```
```html
<p transition:fly={{ y: 200, duration: 2000 }}>
```
> Je kan ook parameters meegeven aan de transition. Hierbij is de transition reversible en stopt en start die waar op dat moment is ipv dat die z'n animatie af moet maken, of dat die weer naar het begin gaat.

#### **In and out:**
```js
import { fade, fly } from 'svelte/transition';
```
```html
	<p in:fly={{ y: 200, duration: 2000 }} out:fade>
```
> Je kan het ook een in en out transition geven met verschillende soorten transitions.
!! Hierbij is de transition niet in reversed maar gaat alleen maar 1 kant op...wat logisch is want je vuurt hem maar 1 keer.

#### **Custom CSS transitions:**
In de `svelte/transition` module zijn een paar built-in transitions gemaakt die je kan gebruiken, maar je kan ook je custom css transitions maken!!

Dit zijn de dingen die je met de function kan veranderen:
* `delay `— milliseconds before the transition begins
* `duration `— length of the transition in milliseconds
* `easing `— a `p => t` easing function (see the chapter on [tweening](https://svelte.dev/tutorial/svelte/tweens))
* `css `— a `(t, u) => css` function, where `u === 1 - t`
* `tick `— a `(t, u) => {...}` function that has some effect on the node

#### **Custom JS transitions:**
Je moet ervoor zorgen om CSS te gebruiken bij transitions, maar soms kan je bepaalde transition niet alleen met css krijgen, zoals:
```js
	const text = node.textContent;
	const duration = text.length / (speed * 0.01);

	return {
		duration,
		tick: (t) => {
			const i = Math.trunc(text.length * t);
			node.textContent = text.slice(0, i);
		}
	};
```
> Hiermee kan je ervoor zorgen dat de text als een typewriter word weergeven.

#### **Transition events:**
Tis handig om te weten wanneer een transition eindigt of start
```js
let status = $state('waiting...');
```
```html
	<p
		transition:fly={{ y: 200, duration: 2000 }}
		onintrostart={() => status = 'intro started'}
		onoutrostart={() => status = 'outro started'}
		onintroend={() => status = 'intro ended'}
		onoutroend={() => status = 'outro ended'}
	>
```
> Op deze manier kan je de status variable veranderen waneer de transition is gestart of is afgelopen. Ook kan je zien als de intro start/eindigt en de outro start/eindigt.

#### **Globel transitions:**
De transition component werkt alleen als het direct op de box wordt geinteract, bijvoorbeeld als je de individuele box add of remove.
Als je al deze boxen in een for each loop bv wilt adden of removen dan krijg je die transitie niet. Dit komt omdat de transition bij default op local zit.
```html
<div transition:slide|global>
```
> Als je de transition op global zet dan interact de transition met elke block dat de transition containt.

#### **Key blocks:**
Een key block detroyed en recreate hun content wanneer een expression verandert.
```html
{#key i}
	<p in:typewriter={{ speed: 10 }}>
		{messages[i] || ''}
	</p>
{/key}
```
> Dus wanneer de index van de message veranderd played de `typewriter` transition van de `transition.js`

## Advanced Svelte
### Advanced reactivity
#### **Raw state:**
Dit gaat een beetje verder in bij de deeply reactive %state() (wanneer je een array gebruikt bijvoorbeeld). Dit zorgt ervoor dat die wat die niet meer gebruikt verwijderd?
Soms wil je dat niet. soms change je geen individual property of het is belangrijk dat je het referentie materiaal bewaard.
Hiervoor gebruik je raw state instead:
```js
let data = $state.raw(poll())
```
> Dus je maakt de s$state property raw van. 
!! mtating van raw state heeft geen direct effect. Vaake is het niet goed om non-reactive state te muteren.

Bij $state.raw worden wijzigingen alleen gedetecteerd als je de hele variabele opnieuw toewijst.
$state.raw gebruik je als je de volledige controle wilt over wanneer de UI wordt bijgewerkt. 

#### **Reactive classes:**
JS classes kunnen ook reactive zijn in Svelte. 
```js
class Box {
		width = $state(0);
		height = $state(0);
		area = $derived(box.width * box.height);

		constructor(width, height) {
			this.width = width;
			this.height = height;
		}

		embiggen(amount) {
			this.width += amount;
			this.height += amount;
		}
	}
```
> Voorbeeld van een class die reactive is.

Naast `$state` en `$derived` kan je ook `$state.raw` en `$derived.by` gebruiken.

#### **Getters and setters:**
Je kan getting en setters gebruiken in svelte. Je moet wel eerst wat je bijvoorbeeld een max waarde wilt maken het naar een private property maken dat doe je met een #.

Getters: word aangeroepen wanneer je een eigenschap leest
Setters: word aangeroepen wanneer je een eigenschap wilt wijzigen.

```html
<script>
	const MAX_SIZE = 200;

	class Box {
		#width = $state(0);
		#height = $state(0);
		area = $derived(this.width * this.height);

		constructor(width, height) {
			this.#width = width;
			this.#height = height;
		}

		get width() {
			return this.#width
		}

		get height() {
			return this.#height
		}

		set width(value) {
			this.#width = Math.max(0, Math.min(MAX_SIZE, value))
		}

		set height(value) {
			this.#height = Math.max(0, Math.min(MAX_SIZE, value))
		}

		embiggen(amount) {
			this.width += amount;
			this.height += amount;
		}
	}

	const box = new Box(100, 100);
</script>
```
> Voorbeeld van hoe je getters en setters gebruikt^^

#### **Reactive built-ins:**
Je kan in Svelte reactive classes gebruuiken die built in zitten zoals, `Map`, `Set`, `Date`, `URL` en `URLSearchParams`

```js
	import { SvelteDate } from 'svelte/reactivity';

	let date = new SvelteDate();
```
> Met dit kan je een date gebruiken die vanzelf veranderd

#### **Stores:**
In plaats van het gebruiken van Svelte 5 runes kan je ook stores gebruiken.

```js
import { writable } from 'svelte/store'
export let count = writable(0);
```
> Zo maak je een store aan

!! Met een store hoef je niet in een .svelte.js file te werken, maar dit kan gewoon in een .js file gedaan worden.

<script>
	import { count } from './shared.js';
</script>

<button onclick={() => {$count += 1}}>
	clicks: {$count}
</button>
> Dit is hoe je de store toepast in de output. Het is reactive dus er moet een $ voor staan.

Stores gebruik je meer voor gedeelde status tussen componenten en complexe of externe datastructuren (bijv. fetch-cache).

### Reusing content
#### **Snippets and render tags:**
Snippets zijn een beetje zelfde als components, maar dan in hetzelfde file
```html
		{#snippet monkey(emoji, description)}
			<tr>
				<td>{emoji}</td>
				<td>{description}</td>
				<td>\u{emoji.charCodeAt(0).toString(16)}\u{emoji.charCodeAt(1).toString(16)}</td>
				<td>&amp#{emoji.codePointAt(0)}</td>
			</tr>
		{/snippet}

		{@render monkey('🙈', 'see no evil')}
		{@render monkey('🙉', 'hear no evil')}
                {@render monkey('🙊', 'speak no evil')}
```
> De `#snippet` is een soort van for each loop en de `@render` tag is de data die de snippet meekrijgt.

#### **Passing snippets to components:**
Je kan snippets ook door components halen
```html
<FilteredList
	data={colors}
	field="name"
	{header}
	{row}
></FilteredList>

{#snippet header()}
	<header>
		<span class="color"></span>
		<span class="name">name</span>
		<span class="hex">hex</span>
		<span class="rgb">rgb</span>
		<span class="hsl">hsl</span>
	</header>
```
> Dit zit in de app.html output 
```js
	let { data, field, header, row } = $props();
```
```html
	<div class="header">
		{@render header()}
	</div>
```
> In de components render je de snippet dan mee.

#### **Implicit snippet props:**
Je kan ook snippets in een component zetten, dan hoef je het ook niet extra mee te geven:

```html
<FilteredList data={colors} field="name">
	{#snippet header()}
		<header>
			<span class="color"></span>
			<span class="name">name</span>
			<span class="hex">hex</span>
			<span class="rgb">rgb</span>
			<span class="hsl">hsl</span>
		</header>
	{/snippet}

	{#snippet row(d)}
		<div class="row">
			<span class="color" style="background-color: {d.hex}"></span>
			<span class="name">{d.name}</span>
			<span class="hex">{d.hex}</span>
			<span class="rgb">{d.rgb}</span>
			<span class="hsl">{d.hsl}</span>
		</div>
	{/snippet}
</FilteredList>
```
> Dus minder regels heb je nodig op deze manier.

Omdat header geen parameters heeft (data ergens anders vandaan) hoeft het niet in een snippet en wordt als een children snippet gezien.
```html
<FilteredList data={colors} field="name">
		<header>
			<span class="color"></span>
			<span class="name">name</span>
			<span class="hex">hex</span>
			<span class="rgb">rgb</span>
			<span class="hsl">hsl</span>
		</header>
	
	{#snippet row(d)}
		<div class="row">
			<span class="color" style="background-color: {d.hex}"></span>
			<span class="name">{d.name}</span>
			<span class="hex">{d.hex}</span>
			<span class="rgb">{d.rgb}</span>
			<span class="hsl">{d.hsl}</span>
		</div>
	{/snippet}
</FilteredList>
```
> Dit is dan de output van de component in app.svelte

```js
	let { data, field, children, row } = $props();
```
```html
	<div class="header">
		{@render children()}
	</div>
```
> De header moet je dan als children meegeven.

### Motion
#### **Tweened values:**
Je kan tween gebruiken van svelte (werkt niet als js uit staat). Werkt als een soort transition animatie.

```js
	import { Tween } from 'svelte/motion';

	let progress = new Tween(0);
```
```html
<progress value={progress.current}></progress>

<button onclick={() => (progress.target = 0)}>
	0%
</button>
```
> Zo kan je tween gebruiken :)

```js
	import { cubicOut } from 'svelte/easing'
	
	let progress = new Tween(0, {
		duration: 400,
		easing: cubicOut
	});
```
> Dit is om wat easing toe te voegen

#### **Springs:**
Spring is een alternative class van Tween. Het werkt beter wanneer iets super veel veranderd, zoals een custom muis.
```js
	import { Spring } from 'svelte/motion';

	let coords = new Spring({ x: 50, y: 50 });
	let size = new Spring(10);
```
> Zo importeer je hem en geef je hem weer.

```html
<svg
	onmousemove={(e) => {
		coords.target = { x: e.clientX, y: e.clientY };
	}}
	onmousedown={() => (size.target = 30)}
	onmouseup={() => (size.target = 10)}
	role="presentation"
>
```
> Net als bij tween heeft de spring ook een writable target property (wat verandert van plek, wat momtion heeft, input van verandering) en een current (wat veranderd moet worden). De svg moet een target krijgen want daar zit de mousemove event in wat data krijgt hoe het verandert.

```html
<circle
	cx={coords.current.x}
	cy={coords.current.y}
	r={size.current}
></circle>
```
> Circle is degenen die de animatie moet krijgen, daarom heeft het een current.

```js
	let coords = new Spring({ x: 50, y: 50 }, {
		stiffness: 0.1,
		damping: 0.25
	});
```
> Je kan de stiffness en damping ook meegeven

#### **Contenteditable bindings:**
Je kan ook elements met een [conenteditable](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/contenteditable) attribute binden met `bind:innerHTML={}`

```html
<script>
	let html = $state('<p>Write some text!</p>');
</script>

<div bind:innerHTML={html} contenteditable></div>

<pre>{html}</pre>

<style>
	[contenteditable] {
		padding: 0.5em;
		border: 1px solid #eee;
		border-radius: 4px;
	}
</style>
```

#### **Each block bindings:**
```html
		{#each todos as todo}
			<li class={{ done: todo.done }}>
				<input
					type="checkbox"
					bind:checked={todo.done}
				/>

				<input
					type="text"
					placeholder="What needs to be done?"
					bind:value={todo.text}
				/>
			</li>
		{/each}
```
> Je kan ook properties binden in een for each block.

#### **Media elements:**
Je kan audio en video properties nbinden om het makkelijker te maken om een UI hiervoor te maken.

```html
	<audio
		{src}
		bind:currentTime={time}
		bind:duration
		bind:paused
		onended={() => {
			time = 0
		}}
		></audio>
```
> Zo kan je bijvoorbeeld meerdere dingen binden voor een audio element

Dit is alles wat je kan binden met een audio en video element:
* `duration `— the total duration, in seconds
* `buffered `— an array of `{start, end}` objects
* `seekable `— ditto
* `played `— ditto
* `seeking `— boolean
* `ended `— boolean
* `readyState `— number between (and including) 0 and 4

<br>

* `currentTime `— the current position of the playhead, in seconds
* `playbackRate `— speed up or slow down (`1` is ‘normal’)
* `paused `— this one should be self-explanatory
* `volume `— a value between 0 and 1
* `muted `— a boolean value where true is muted

!! videos hebben ook een `videoWidth` en `videoHeight` die je kan binden

#### **Dimensions:**
Je kan ook de `clientWidth`, `clientheight`, `offsetWidth` en `offsetheight` meegeven aan de bindings:

```html
<script>
	let width = $state();
	let height = $state();
	let size = $state(42);
</script>

<div bind:clientWidth={width} bind:clientHeight={height}>
	<span style="font-size: {size}px" contenteditable>
		edit this text
	</span>

	<span class="size">{width} x {height}px</span>
</div>
```
> De `ResizeObserver` wordt dan automatisch geupdate door Svelte

#### **This:**
Je kan een bind:this element 
```js
	let canvas
```
```html
<canvas bind:this={canvas} width={32} height={32}></canvas>
```
> De this verwijst op de html tag

#### Component bindings:
Je kan ook component props binden ipv alleen properties van DOM elements
```js
	let { value= $bindable(''), onsubmit } = $props();
```
> Dit is in de component

```html
<Keypad bind:value={pin} {onsubmit} />
```
> hierbij is de output weergegeven in de app.svelte. Dus nu is de bind niet weergegeven in de app.svelte script, maar in de component script

#### **Binding to component instances:**
Je kan ook `bind:this` gebruiken bij component elements. 
```js
	export function clear() {
		context.clearRect(0, 0, canvas.width, canvas.height);
	}
```
> Dit is dan in de component te zien

```js
	let canvas;
```
```html
	<Canvas bind:this={canvas} color={selected} size={size} />
```
> Dit is in de app.svelte, dus dan bind je het component canvas als canvas variable

### Advanced transitions
#### Deferred transitions
Svelte heeft ook dat je transitions kan defer zodat de 