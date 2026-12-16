# Mapa repo: katalog-ksiazek-react

Stan na 2026-12-16 (HEAD `b6b5210`). Pełna historia: 29 commitów od 2025-12-15. Źródła podane przy każdym twierdzeniu.

## 1. TL;DR

Biblioteka ABE w React 18 + Vite: SPA czytające katalog Wolnych Lektur (`https://wolnelektury.pl/api/books/` i `/api/books/<slug>/`), bez backendu, wdrażane na Vercel. To najstarsza z sześciu implementacji; pozostałe repo `katalog-ksiazek-*` są z niej (lub z wersji vue) przeniesione. Kod żyje w jednym module domenowym `src/modules/product/` z warstwami presentation / hooks / application / domain / infrastructure; reszta (`banner`, `shell`, `shared`) to cienka warstwa UI. Większość pracy to prezentacja i style: 198 z ~400 dotknięć plików przypada na `product/presentation` (`git log --name-only`, bez `dist/` i lockfile). Boli: śledzony w gicie `dist/`, nieaktualny `README.md`, zewnętrzne API z pułapkami (miniatury 404, XML bez CORS) i brak jakichkolwiek testów.

```mermaid
flowchart LR
  App[App.tsx + routes.ts] --> P[presentation<br/>pages, components]
  P --> H[hooks<br/>useQuery / useFilteredProducts]
  H --> A[application<br/>ProductFacade, ProductFilterFacade, ProductContext]
  A --> H
  A --> D[domain<br/>Product, ProductFilterService]
  A --> I[infrastructure<br/>ProductDataService, adapters, DTO]
  I --> D
  P --> D
  I --> WL[(Wolne Lektury API<br/>+ /wl-xml proxy)]
```

## 2. Teren

| Obszar | Dotknięć plików | Charakter |
|---|---|---|
| `src/modules/product/presentation` | 198 | rdzeń pracy: strony `HomePage`, `ProductListingPage`, `ProductCardPage`, komponenty `ProductBox`, `ProductFilters`, `DownloadModal`, `ProductAttribution` |
| `src/modules/product/infrastructure` | 35 | głęboki: axios, mapowanie DTO, licencja z XML (`productAdapterUtils.ts`) |
| `src/modules/product/domain` | 25 | płytki: model `Product` + filtrowanie |
| `src/modules/shared/ui`, `banner`, `shell` | 21 / 14 / 10 | peryferia UI |
| `src/styles` | 12 | tokeny i mixiny SCSS, wstrzykiwane globalnie przez `vite.config.ts` |
| `src/presentation`, `src/application`, `src/domain`, `src/infrastructure` | 15 / 10 / 3 / 3 | martwe: pierwotny układ warstw z `d99924a`, zastąpiony modułami w `acef4d6` |

Źródło: `git log --format=%h --name-only`, pogrupowane po `src/modules/<moduł>/<warstwa>`.

Aktywność w czasie (`git log --date=short`):
- 2025-12-15 → 2026-01-04: 20 commitów, budowa całości na gałęzi `feature/free-books-v1-typescript` (merge `a534480`). Commity masowe dotykające wszystkiego: `577fb10` migracja JS→TS (31 plików), `b6fc4b7` cleanup (36), `d8e596e` CSS→SCSS (33), `6d752aa` BEM (31), `faa9ef2` prettier (51, formatowanie). Te commity zawyżają co-change i nie oznaczają realnego sprzężenia.
- 2026-02: 5 jednoplikowych poprawek (robots, nagłówek bannera).
- 2026-10-24: `62d4251` redesign „siatka” (25 plików, prawie same `.scss` + `src/styles/_tokens.scss`), `3c9af74` licencja z XML.
- 2026-12-16: `b6b5210` naprawa miniatur na liście.

`dist/` jest śledzony (`git ls-files dist`), ale ostatnio aktualizowany w `faa9ef2` (2026-01-04), więc jest nieaktualny względem źródeł; Vercel i tak buduje ze źródeł.

## 3. Realne powiązania

**Graf importów** (metoda: ręczny `grep -rnE "from ['\"]" src`, nie dependency-cruiser; przybliżony, pomija importy dynamiczne i SCSS):
- `presentation` → `hooks`, `domain` (typy `Product`, `IProductFilters`), `shared/ui`, `routes.ts`. Nie importuje `infrastructure` ani DTO.
- `hooks` → `application` (`productFacade`, `productFilterFacade`, `useProductContext`).
- `application/context/ProductContext.tsx` → `hooks/useProductsCollectionQuery.ts`: **cykl na poziomie katalogów** `application ↔ hooks` (nie na poziomie plików).
- `application/ProductFacade.ts` → `infrastructure/data-services/ProductDataService.ts`: **naruszenie odwrócenia zależności**; fasada zależy od konkretnej klasy, nie od interfejsu w `domain`.
- `infrastructure/utils/productAdapterUtils.ts` → `domain/interfaces/IProduct.interface.ts`: poprawny kierunek (infra → domain).
- `product/presentation/pages/HomePage` → `banner/presentation/...MainBanner`: zależność między modułami.

**Co-change z historii gita** (pomijając commity masowe wymienione wyżej):
- `ProductListAdapter.ts` + `IProductListDto.interface.ts` + `ProductBox.tsx` (`b6b5210`): zmiana pola z API przechodzi przez adapter aż do komponentu.
- `ProductDataService.ts` + `productAdapterUtils.ts` + `ProductDetailAdapter.ts` + `Product.ts` + `ProductAttribution.tsx` + `vite.config.ts` + `vercel.json` (`3c9af74`): nowe pole z API dotyka wszystkich warstw plus konfiguracji proxy w dwóch miejscach.
- `src/styles/*` + prawie każdy `*.scss` (`62d4251`, `29aa375`): tokeny są globalne, więc zmiana tokenu = przegląd wszystkich komponentów.

Nic nie jest generowane: brak kodegenu i mocków (`axios-mock-adapter` jest w `package.json`, ale nie jest importowany, `grep -rn mock src`). Wyjątek: `dist/` zmienia się przez `npm run build`, nie ręcznie.

## 4. Strefy ryzyka

1. **`ProductListAdapter.ts` / `IProductListDto.interface.ts`**: `simple_thumb` i `cover_thumb` z `/api/books/` zwracają 404; lista używa `cover` z prefiksem `https://wolnelektury.pl/media/` (`b6b5210`). Kopiowanie wzorca ze starszych wersji przywraca błąd.
2. **Proxy `/wl-xml/`**: dwie definicje, `vite.config.ts` (dev) i `vercel.json` (prod); rozjazd psuje licencję tylko na jednym środowisku (`3c9af74`).
3. **`dist/` w gicie**: łatwo przypadkiem scommitować wynik builda: każdy `npm run build` zmienia śledzone pliki w `dist/`.
4. **`ProductDataService.getDistinctValues`**: każde `getAuthors/getEpochs/...` pobiera całe `/books` od nowa; obecnie nieużywane (`grep getAuthors src`), ale pułapka przy ponownym użyciu.
5. **Brak testów i CI**: brak `*.test.*`, `*.spec.*`, `.github/`; jedyną bramą jest `tsc` w `npm run build`.
6. **Dokumentacja wprowadza w błąd**: `README.md` opisuje mocki i pliki `.js`; `src/modules/README.md` opisuje alias `@/` i podmoduły `product-card`/`product-listing`, których nie ma.

## 5. Kogo zapytać (źródła prawdy)

Jeden autor: Adam Beksa (28 commitów; 1 jako „Adam”, `git log --format=%an | sort | uniq -c`).

| Strefa | Źródło prawdy |
|---|---|
| Kształt danych, miniatury, licencje | dokumentacja i odpowiedzi API Wolnych Lektur (`https://wolnelektury.pl/api/`); `IProductListDto`/`IProductDto` jako zapis obserwacji |
| Zachowanie produktu, UX, redesign | autor; repo-rodzeństwo `katalog-ksiazek-{angular,astro,next-js,nuxt,vue}` jako implementacje referencyjne tego samego katalogu |
| Wdrożenie | projekt Vercel autora (`vercel.json`); domena `biblioteka-react.adambeksa.pl`; `katalog-ksiazek-react.vercel.app` (zweryfikowane 2026-12-16: pole homepage repo na GitHubie i linki na adambeksa.pl) |

## 6. Pierwszy dzień

1. `src/App.tsx` + `src/routes.ts`: trasy `/`, `/products`, `/produkt/:id` i `ProductProvider`.
2. `src/modules/product/infrastructure/data-services/ProductDataService.ts`: całe I/O z API i proxy XML.
3. `src/modules/product/infrastructure/adapters/ProductListAdapter.ts` i `ProductDetailAdapter.ts`: DTO → `Product`.
4. `src/modules/product/domain/Product.ts`: model, na którym pracuje UI.
5. `src/modules/product/application/context/ProductContext.tsx` + `hooks/useFilteredProducts.ts`: przepływ listy i filtrów.
6. `src/modules/product/presentation/pages/ProductListingPage/ProductListingPage.tsx` i `components/ProductBox/ProductBox.tsx`: główny widok.
7. `vite.config.ts` + `vercel.json`: proxy, rewrites SPA, globalne SCSS.

## 7. Ograniczenia

- Okno: cała historia (2025-12-15 → 2026-12-16), 29 commitów; to mało, więc liczby dotknięć są wrażliwe na kilka commitów masowych.
- Graf importów ręczny (grep), bez narzędzia; nie obejmuje SCSS (`additionalData` w `vite.config.ts`) ani zależności runtime od API.
- Mapa nie mówi nic o wydajności, dostępności ani o tym, czy repo-rodzeństwo nadal zachowuje się identycznie: `unknown`.
- Pliki `.css` obok `.scss` (np. `ProductBox.css`) są śledzone, ale nieimportowane od migracji `d8e596e`; traktowane jako martwe.
