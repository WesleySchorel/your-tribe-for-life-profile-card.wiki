# 🔧 Bouwen

In de bouwfase heb ik verschillende methoden en technieken gebruikt en ingezet om het ontwerp te realiseren.

Ik ben begonnen met het bouwen van een website met Sveltekit. Ik heb hier components aangemaakt om te kijken hoe dit werkte en dingen getest in Sveltekit zoals +layout.svelte en een global.css om Sveltekit een beetje onder de knie te krijgen.

Daarna ben ik bezig gegaan met Prismic. Dit was wat lastiger en ik ben hier meerdere keren opnieuw mee gestart. 

Met behulp van de documentatie, tutorials en hulp van klasgenoten ben ik het steeds beter gaan begrijpen. Ik hben na het volledig opgezet was nog 1 keer volledig opnieuw begonnen om te kijken of alles in 1 keer zou lukken. De stappen die ik gedaan heb zijn:

* Een reposotory aanmaken in het prismic dashboard.
* Het starter launch command uitgevoerd npx @slicemachine/init@latest --repository test --starter sveltekit-starter-prismic-multi-page
* De slicemachine openen `npm run slicemachine`
* De pagina openen `npm run dev`

Vervolgens heb ik een page in de slice machine aangemaakt met een uid. Hierin heb ik een slices aangemaakt waarin content geplaatst kan worden via het dashboard. Deze data haal ik op in mijn code.

```js
import { createClient } from "$lib/prismicio"

export async function load({fetch, request}){
    const client = createClient({fetch, request})

    const document = await client.getByUID('homepage', 'homepage')

    return document.data
}
```
