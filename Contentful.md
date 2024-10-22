## Contenful + 11ty
### Commits:
Heb in de commits van de choices choices repo (11ty-framework) uitgelegd wat men bevindingen zijn met elke commit.

Begin: [Begin Contentful inloaden](https://github.com/Anna-Kyra/11ty-framework/commit/e11018c2238c906d3fdfc527fb4b7c58a7c92bed)
Eind, tot nu toe: [env file fixie](https://github.com/Anna-Kyra/11ty-framework/commit/54e6d1f5bb614a4c7f9da26f4065540162b0c0f3)

#### Notities commits:
<details>
<summary> Alles wat in de commits staat als uitleg wat ik gedaan heb  </summary>

[Begin Contentful inloaden](https://github.com/Anna-Kyra/11ty-framework/commit/e11018c2238c906d3fdfc527fb4b7c58a7c92bed) <br>
bron: https://www.contentful.com/blog/integrating-contentful-with-eleventy-create-static-sites/

- In _data is contentful.js
- {{ contentful }} in je html zetten
- in .env file je api keys zetten

- npm install --save-dev contentful dotenv
- require('dotenv').config() boven aan je .eleventy.js zetten
- - dan wordt het toegevoegd aan de progess.env

met
pagination:
   data: contentful

maakt hij pagina's aan uit contentful in de public map.

[Redirect 1.0](https://github.com/Anna-Kyra/11ty-framework/commit/30c6f53ba7e95b44b3132a075559ea9b040b274a) <br>
bron: https://www.sitebuilderone.com/blog/11ty-url-redirections.html

Geprobeert om een redirect te maken van / naar /home

werkt nog niet echt

[Redirect 1.2](https://github.com/Anna-Kyra/11ty-framework/commit/c064be516712f851e273a17d0a3cdd1eda2f33d5)

Bron: https://www.sitebuilderone.com/blog/11ty-url-redirections.html

Method 2: Generating Redirect Files

Zo geprobeert, werkt nogsteeds niet.

proberen of de netflify plugin wel werkt

</details>

## Netlify
<img width="1680" alt="Scherm­afbeelding 2024-10-21 om 16 32 08" src="https://github.com/user-attachments/assets/91adaa6f-5dbe-41fc-8633-a7a26c026b2a">

! Niet vergeten om de env file tokens in netlify te zetten bij de environment deployments!!!


### Bronnen
Contentful met 11ty, Contentful docs: https://www.contentful.com/blog/integrating-contentful-with-eleventy-create-static-sites/