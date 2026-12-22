<p align="center">
  <img src="assets/dotfood.gif" width="192" height="192" alt="DotFood logo switching between light and dark themes">
</p>

<h3 align="center">What can I cook with what I have?</h3>

<p align="center">
  DotFood for Android finds recipes based on up to nine ingredients.<br>
  See what’s missing from each recipe and save favorites offline.
</p>

<p align="center">
  <a href="#find-a-recipe">How it works</a> ·
  <a href="#build-and-test">Build</a> ·
  <a href="#project-structure">Code</a> ·
  <a href="RELEASE_NOTES.md">Alpha 2 (RU)</a>
</p>

<p align="center">
  <a href="assets/gallery/catalog.svg"><img src="assets/gallery/catalog.svg" width="23%" alt="Catalog with recipes by name and cuisine"></a>
  <a href="assets/gallery/crafting-dark.svg"><img src="assets/gallery/crafting-dark.svg" width="23%" alt="Onion, garlic and tomato in the dark Crafting Table grid"></a>
  <a href="assets/gallery/matches.svg"><img src="assets/gallery/matches.svg" width="23%" alt="Crafting Table showing three of nine ingredients for Baingan Bharta"></a>
  <a href="assets/gallery/recipe-dark.svg"><img src="assets/gallery/recipe-dark.svg" width="23%" alt="Ingredient checklist for Arepa Pabellón in dark mode"></a>
</p>

<details>
<summary>View four more screenshots</summary>

<p align="center">
  <a href="assets/gallery/filters.svg"><img src="assets/gallery/filters.svg" width="23%" alt="Filters with chicken, Indian cuisine and rice selected"></a>
  <a href="assets/gallery/search.svg"><img src="assets/gallery/search.svg" width="23%" alt="Search results for chicken in dark mode"></a>
  <a href="assets/gallery/favorites.svg"><img src="assets/gallery/favorites.svg" width="23%" alt="Favorites sorted by date"></a>
  <a href="assets/gallery/dark.svg"><img src="assets/gallery/dark.svg" width="23%" alt="Catalog in dark mode"></a>
</p>

</details>

## Find a recipe

Have **onions, garlic and tomatoes** on hand? Select them in **Crafting Table** and open **Recipes**. The example above shows Baingan Bharta. You have **3 of 9 ingredients**, and the card lists the six you still need.

- **Cook now.** Turn on **Only using selected products** to hide recipes with missing ingredients. Check quantities separately.
- **Browse the catalog.** Search by name or filter by dish type, cuisine, ingredients and allergens. Allergen filters depend on [TheMealDB](https://www.themealdb.com/) ingredient lists, which can be incomplete.
- **Save for later.** Add a recipe to **Favorites** to keep its ingredients and instructions on your device. Group saved recipes by category or cuisine and open them offline.

<details>
<summary>How DotFood ranks matches and counts results</summary>

Each match includes every distinct ingredient you selected. DotFood checks ingredient names and variants, then shows recipes with the fewest missing ingredients first.

New searches use TheMealDB. Each Crafting Table search checks up to 40 new recipes alongside saved and cached recipes. When the app reports a limited search, the count covers only the recipes it checked.

</details>

## Build and test

**Android 8.0+** · Kotlin · Jetpack Compose · [MIT License](LICENSE)

Install JDK 25, Android SDK Platform 37.1 and Build Tools 36.0.0. Set `JAVA_HOME` and `ANDROID_HOME` to the JDK and Android SDK directories. The project includes the Gradle wrapper.

```sh
git clone https://github.com/sipprodd/dotfood-mvp.git
cd dotfood-mvp
./gradlew :app:assembleDebug :app:testDebugUnitTest
```

The APK is at `app/build/outputs/apk/debug/app-debug.apk`. To install it on a connected device or emulator, run `./gradlew :app:installDebug`. On Windows, use `gradlew.bat`.

Debug builds use the shared [TheMealDB development key](https://www.themealdb.com/api.php). You can build and run the app without a personal key or local contact settings.

<details>
<summary>Release configuration</summary>

For closed testing, set `DOTFOOD_INTERNAL_TESTING=true` in the root `local.properties`. For a production build, remove that flag and supply `THEMEALDB_API_KEY` as an environment variable or a Gradle user property.

The optional release settings `DOTFOOD_EMAIL`, `DOTFOOD_TELEGRAM_USERNAME`, `DOTFOOD_ABOUT_AUTHOR` and `DOTFOOD_ABOUT_LOCATION` come from `local.properties`. If a contact is missing, the feedback screen offers to copy the message. Keep this file out of Git. Anyone with the APK can read the values embedded in it.

</details>

## Project structure

The app has one Gradle module, [`:app`](app). [MainActivity](app/src/main/java/dev/dotfood/MainActivity.kt) starts the app and [DotfoodApp](app/src/main/java/dev/dotfood/DotfoodApp.kt) handles navigation.

| Package | Responsibility |
| --- | --- |
| [catalog](app/src/main/java/dev/dotfood/catalog) | Search, filtering and pagination |
| [crafting](app/src/main/java/dev/dotfood/crafting) | Product aliases, ingredient matching and ranking |
| [recipe](app/src/main/java/dev/dotfood/recipe) | Ingredient checklists and cooking instructions |
| [favorites](app/src/main/java/dev/dotfood/favorites) | Saved recipes, sorting and grouping |
| [data](app/src/main/java/dev/dotfood/data) | Retrofit requests, Room storage and recipe parsing |
| [settings](app/src/main/java/dev/dotfood/settings) | DataStore preferences, appearance and feedback |
| [ui](app/src/main/java/dev/dotfood/ui) | Shared Compose components and theme |

The [unit tests](app/src/test/java/dev/dotfood) cover ingredient matching, allergen filtering, saved recipes and localization.

## Attribution

DotFood source code is available under the [MIT License](LICENSE). Recipes and meal photographs shown in the app come from [TheMealDB](https://www.themealdb.com/).
