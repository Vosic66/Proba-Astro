# Client-First Astro starter

Polazni projekat za nove sajtove. Prevodi Finsweet Client-First sistem imenovanja u čist CSS sa CSS varijablama.

- Astro 7, bez Tailwind-a, bez UI biblioteka, bez React-a
- Jedina zavisnost je `astro`
- Sve vrednosti (boje, razmaci, fontovi, širine) su CSS varijable u jednom fajlu

## Pokretanje

Potreban je Node.js 22.23.4 ili noviji (zahtev Astro-a 7).

```bash
npm install      # instalacija
npm run dev      # razvojni server na http://localhost:4321
npm run build    # produkcijski build u folder dist/
npm run preview  # pregled builda
```

## Struktura projekta

```
public/
  favicon.svg
src/
  styles/
    variables.css    sve vrednosti: boje, razmaci, fontovi, širine, radijusi
    utilities.css    Client-First utility klase
    global.css       ulazna tačka: redosled slojeva, reset, osnovni stilovi, dugme
  layouts/
    Layout.astro     page-wrapper > navbar + main-wrapper + footer
  components/
    Navbar.astro     globalna komponenta (navbar_component)
    Hero.astro       sekcija (section_hero)
    CardsSection.astro  sekcija (section_cards)
    Footer.astro     globalna komponenta (footer_component)
  pages/
    index.astro      početna stranica, sastavljena od sekcija
```

Struktura stranice:

```
page-wrapper
  navbar_component       van <main>
  main-wrapper (<main>)
    section_hero
    section_cards
  footer_component       van <main>
```

## Pravila imenovanja

| Šta | Obrazac | Primer |
| --- | --- | --- |
| Sekcija | `section_ime` | `section_hero`, `section_cards` |
| Element unutar sekcije | `ime_element` | `hero_content`, `cards_item` |
| Element sa više reči | `ime_element-opis` | `navbar_logo-link`, `navbar_menu-button` |
| Globalna komponenta (nije sekcija) | `ime_component` | `navbar_component`, `footer_component` |
| Varijanta (kombo klasa) | `is-varijanta` | `button is-secondary` |
| Utility klasa | crtice, bez donje crte | `padding-global`, `text-size-medium` |

Donja crta (`_`) znači da je klasa custom i vezana za jednu sekciju ili komponentu. Klasa bez donje crte je utility i koristi se svuda.

## Struktura sekcije

Svaka sekcija ima istu strukturu:

```html
<section class="section_ime">
  <div class="padding-global">            <!-- razmak od ivica ekrana -->
    <div class="container-large">         <!-- maksimalna širina i centriranje -->
      <div class="padding-section-large"> <!-- vertikalni razmak sekcije -->
        <!-- sadržaj -->
      </div>
    </div>
  </div>
</section>
```

Širina kontejnera: `container-small`, `container-medium`, `container-large`.
Visina sekcije: `padding-section-small`, `padding-section-medium`, `padding-section-large`.

## Pravila za stilove

1. **Razmaci i tipografija idu samo preko utility klasa.** Margine, padding, veličina, debljina i poravnanje teksta se ne pišu u custom klasama.
2. **Custom klase (`hero_content`, `cards_list`) drže samo raspored i izgled:** flex, grid, `gap`, pozadina, ivica, radijus. Vrednosti uvek preko `var(--...)`.
3. **Nema direktno upisanih vrednosti.** Sve dolazi iz `variables.css`. Izuzeci su vrednosti koje nisu deo dizajna: `0`, `100%`, `auto`, `none` i breakpointi u `@media`, jer CSS ne dozvoljava `var()` u uslovu medija upita.
4. **Stil komponente uvek ide u `@layer components`** (vidi sledeći odeljak).

## CSS slojevi (cascade layers)

Sav CSS je raspoređen u slojeve. Kasniji sloj uvek pobeđuje raniji, bez obzira na specifičnost selektora i redosled učitavanja:

| Sloj | Šta sadrži | Gde |
| --- | --- | --- |
| `tokens` | varijable | `variables.css` |
| `reset` | reset browser stilova | `global.css` |
| `base` | podrazumevani izgled tagova (`body`, `h1`–`h6`, `a`) | `global.css` |
| `components` | `.button`, struktura stranice i stilovi svih `.astro` komponenti | `global.css`, komponente |
| `utilities` | utility klase | `utilities.css` |

Posledica: utility klasa uvek ima poslednju reč, bez `!important`. To je bitno jer Astro selektorima u komponentama dodaje atribut (`.cards_item[data-astro-cid-...]`), pa oni imaju veću specifičnost od običnih klasa. Bez slojeva bi stil komponente pregazio utility klasu na istom elementu.

Redosled slojeva je zaključan prvim `<style>` tagom u `<head>`-u u `Layout.astro` i na vrhu `global.css`. Ako ga menjaš, promeni ga na oba mesta.

Stil komponente se uvek omotava u sloj:

```astro
<style>
  @layer components {
    .hero_content {
      display: flex;
      gap: var(--space-medium);
    }
  }
</style>
```

CSS van sloja pobeđuje sve slojeve, pa bi pregazio i utility klase.

## Utility klase

| Grupa | Klase |
| --- | --- |
| Struktura | `padding-global`, `container-small/medium/large`, `padding-section-small/medium/large` |
| Naslovi | `heading-style-h1` … `heading-style-h6` |
| Veličina teksta | `text-size-tiny/small/regular/medium/large` |
| Debljina | `text-weight-light/normal/medium/semibold/bold/xbold` |
| Poravnanje | `text-align-left/center/right` |
| Stil teksta | `text-style-allcaps`, `text-style-muted` |
| Boja teksta | `text-color-primary/secondary/alternate/brand` |
| Boja pozadine | `background-color-primary/secondary/alternate/brand` |
| Margine | veličina `margin-0`, `margin-tiny` … `margin-xxhuge` + smer `margin-top/bottom/left/right/vertical/horizontal` |
| Padding | veličina `padding-0`, `padding-tiny` … `padding-xxhuge` + smer `padding-top/bottom/left/right/vertical/horizontal` |
| Maksimalna širina | `max-width-xxsmall` … `max-width-xxlarge`, `max-width-full`, `max-width-full-tablet/mobile-landscape/mobile-portrait` |
| Centriranje | `align-center` |
| Sakrivanje | `hide`, `hide-tablet`, `hide-mobile-landscape`, `hide-mobile-portrait` |

Skala veličina za margine i padding: `tiny`, `xxsmall`, `xsmall`, `small`, `medium`, `large`, `xlarge`, `xxlarge`, `huge`, `xhuge`, `xxhuge`.

### Naslovi: tag i izgled su odvojeni

Tag određuje značenje, klasa određuje izgled. `<h2 class="heading-style-h4">` je semantički h2, a vizuelno h4. Bez klase, tag dobija podrazumevanu veličinu iz `variables.css`.

### Margine i padding: dve klase zajedno

```html
<div class="margin-bottom margin-medium">
  <h2 class="heading-style-h2">Naslov</h2>
</div>
```

Klasa veličine (`margin-medium`) postavlja marginu na sve četiri strane, a klasa smera (`margin-bottom`) anulira sve strane osim donje. Klase idu na omotač oko elementa, ne na sam element. Tako se razmak menja bez diranja elementa i bez pravljenja novih klasa. Padding radi isto: `padding-top padding-large`.

## Responsive

Breakpointi su desktop-first, kao u Webflow-u. Stil važi za navedenu širinu i sve manje ekrane:

| Breakpoint | Uređaj | Klasa za sakrivanje |
| --- | --- | --- |
| `max-width: 991px` | tablet | `hide-tablet` |
| `max-width: 767px` | mobile landscape | `hide-mobile-landscape` |
| `max-width: 479px` | mobile portrait | `hide-mobile-portrait` |

Klase se ne menjaju po ekranima, menjaju se samo vrednosti varijabli. Na kraju `variables.css` su `@media` blokovi koji smanjuju veće naslove (h1–h4, `text-size-large/medium`), veće razmake (`large` i više) i padding sekcija. `margin-xlarge` je 4rem na desktopu, a 2.5rem na telefonu, a u HTML-u se ništa ne menja.

## Kako dodati novu sekciju

Primer: sekcija sa utiscima klijenata.

**1. Napravi fajl** `src/components/TestimonialsSection.astro`:

```astro
---
/**
 * Sekcija sa utiscima klijenata.
 * section_testimonials > padding-global > container-large > padding-section-medium > sadržaj
 */
const items = [
  { quote: 'Placeholder utisak klijenta.', author: 'Ime Prezime' },
  { quote: 'Još jedan placeholder utisak.', author: 'Ime Prezime' },
];
---

<section class="section_testimonials" aria-labelledby="testimonials-heading">
  <div class="padding-global">
    <div class="container-large">
      <div class="padding-section-medium">
        <div class="margin-bottom margin-large">
          <h2 id="testimonials-heading" class="heading-style-h2 text-align-center">
            Šta kažu klijenti
          </h2>
        </div>

        <ul class="testimonials_list" role="list">
          {items.map((item) => (
            <li class="testimonials_item">
              <div class="padding-medium">
                <div class="margin-bottom margin-small">
                  <p class="text-size-medium">{item.quote}</p>
                </div>
                <p class="text-size-small text-weight-semibold">{item.author}</p>
              </div>
            </li>
          ))}
        </ul>
      </div>
    </div>
  </div>
</section>

<style>
  @layer components {
    .testimonials_list {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-medium);
    }

    .testimonials_item {
      border: var(--border-width) solid var(--color-border-primary);
      border-radius: var(--radius-medium);
    }

    @media (max-width: 767px) {
      .testimonials_list {
        grid-template-columns: minmax(0, 1fr);
      }
    }
  }
</style>
```

**2. Dodaj je na stranicu** u `src/pages/index.astro`:

```astro
---
import TestimonialsSection from '../components/TestimonialsSection.astro';
---

<Layout title="...">
  <Hero />
  <CardsSection />
  <TestimonialsSection />
</Layout>
```

**Provera pre nego što završiš:**

- Klasa sekcije je `section_ime`, a svi elementi počinju sa `ime_`.
- Struktura je `section > padding-global > container-* > padding-section-*`.
- Margine, padding i tipografija su utility klase, ne custom stilovi.
- Custom klase koriste samo `var(--...)` i omotane su u `@layer components`.
- Naslov sekcije ima `id`, a sekcija `aria-labelledby` sa tim id-jem.

Ako ti treba vrednost koja ne postoji (nova boja, nova veličina), dodaj je kao varijablu u `variables.css`, pa je onda koristi.

## Dugmad

```html
<a href="#" class="button">Primarno dugme</a>
<a href="#" class="button is-secondary">Sekundarno dugme</a>
```

Nova varijanta se dodaje kao kombo klasa u `global.css`, u sloju `components`:

```css
.button.is-small {
  padding: var(--space-xxsmall) var(--space-xsmall);
  font-size: var(--font-size-text-small);
}
```

## Prilagođavanje za novi sajt

Sve se menja u `src/styles/variables.css`:

- **Boje:** promeni osnovnu paletu (`--color-neutral-*`, `--color-brand-*`). Semantičke boje (`--color-text-primary`, `--color-background-secondary`...) pokazuju na paletu i obično ih ne diraš.
- **Font:** promeni `--font-body` i `--font-heading`.
- **Skale:** veličine naslova, razmaci, širine kontejnera i radijusi su u svojim grupama, sa responsive vrednostima na dnu fajla.

### Sopstveni font

Fajlove fonta stavi u `public/fonts/`, pa ih dodaj u `global.css`, u sloj `base`:

```css
@layer base {
  @font-face {
    font-family: "Inter";
    src: url("/fonts/inter-variable.woff2") format("woff2");
    font-weight: 100 900;
    font-display: swap;
  }
}
```

Zatim u `variables.css`:

```css
--font-body: "Inter", system-ui, sans-serif;
```

Ovako font ide sa tvog servera, bez npm paketa i bez Google Fonts zahteva.

## Mobilni meni

Na 767px i manje linkovi u navigaciji prelaze u padajući meni. Dugme menja atribut `aria-expanded`, a CSS na osnovu njega prikazuje meni. Skripta je u `Navbar.astro` i zatvara meni klikom na link i tasterom Escape.
