# 11ty framework
Menu:
- [Bevindingen](https://github.com/Anna-Kyra/i-love-web/wiki/Eleventy/_edit#bevindingen)
- [Installeren](https://github.com/Anna-Kyra/i-love-web/wiki/Eleventy/_edit#installeren)
- [Code opzetten](https://github.com/Anna-Kyra/i-love-web/wiki/Eleventy/_edit#code-opzetten)

## Bevindingen
### Pros
- Kan werken met markdown bestanden.
- Erg snel
- Is goed voor kleine persoonlijke staties projecten
- Kan een 100% lighthouse score voor alles hebben
- Is goed met het maken van blogs

### Cons:
- Probs niet echt goed met grote projecten

## Installeren
Heb bij het installeren aangehouden wat er in de documentatie van 11ty staat vast gehouden.
Hier zijn wat dingen die ik nog niet wist en hoe dit geïnstalleerd moet worden.

### Snel starten (command line)
Om snel te starten kan je het volgende doen:

``` console
npx @11ty/eleventy --serve
```

- `npx` is een command line (cli) tool die node.js packages uitvoert zonder die lokaal te installeren.
- Met `--serve` krijg je de server te zien.

Hierbij wordt een _site mapje aangemaakt waar alle code die gemaakt word, word gegenereerd in gewone html en css.

### Echt installeren

```console
 npm init -y
```
> installeert een nieuw package.json bestand

> met -y wordt alles met ja beantwoord.

```console
 npm install @11ty/eleventy
```
> installeert node_modules _**!zorg ervoor dat in de .gitignore node_modules aanstaand anders kan het niet gepushed worden door de grote.**_

> installeert 11ty

## Code opzetten 0.1
Heb de volgende code opgezet met behulp van deze video: https://www.youtube.com/watch?v=kzf9A9tkkl4 

### layout template (front matter)
In de _includes map een nieuwe file met layout.html zetten <br>
Om een code te refereren kan je de volgende code gebruiken:

```HTML
---
layout: layout.html
---
```
Dus hierbij is de layout.html uit de _include map in de main index.html gezet als partial.

### Hoe code hierin te stoppen
```HTML
{{ content }}
```
Met content kan je dan de code van de andere files regeren hierin. Lijkt op `</slot>` in svelte.

### layout refereren
```JSON
{
    "layout": "layout.html"
}
```
Als je dit in een map gooit, krijgen alle files in deze map de layout.html als template.

### Referen met default

```HTML
{{ title | default: "My blog" }}
```
> In de layout.html file

```HTML
---
title: Post Title
---
```
> In de post file

Als de title niet in de file genoemd is word de default gegenereerd.

collections
```json
{
    "layout": "layout.html",
    "tags": "post"
}
```
> in post.json document tags is een collection. 

```html
{% for post in collections.post %}

{% endfor %}
```
met dit kan je 

### Bronnen
- 11ty get started: https://www.11ty.dev/docs/ 
- Blog voorbeeld: https://www.youtube.com/watch?v=kzf9A9tkkl4

## Code opzetten 2.0
Code opzetten met behulp van de Kevin Powell video: https://www.youtube.com/watch?v=4wD00RT6d-g&list=PLwhCq3ZFGOGgZDg_pnVh15gUfYqWnlWRs


