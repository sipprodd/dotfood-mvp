![DotFood](assets/dotfood.jpg)

**DotFood** is an Android app that finds recipes using ingredients you already have. Pick up to nine products, see which ingredients are missing from each dish, and save recipes for offline use.

**Android 8.0+** · Kotlin · Jetpack Compose · [Alpha 2 release notes (Russian)](RELEASE_NOTES.md) · [MIT license](LICENSE)

| Catalog | Crafting Table | Recipe | Favorites |
|:---:|:---:|:---:|:---:|
| ![Recipes by name and cuisine](screenshots/catalog.png) | ![Baingan Bharta with three of nine ingredients available](screenshots/matches.png) | ![Ingredient checklist for Arepa Pabellón](screenshots/recipe.png) | ![Saved recipes sorted by date](screenshots/favorites.png) |

<details>
<summary>More screenshots</summary>

| Ingredients | Filters | Search | Dark mode |
|:---:|:---:|:---:|:---:|
| ![Onion, garlic and tomato in the nine-slot grid](screenshots/crafting.png) | ![Chicken, Indian cuisine and rice selected](screenshots/filters.png) | ![Search results for chicken](screenshots/search.png) | ![Catalog in dark mode](screenshots/dark.png) |

</details>

## Find a recipe

In **Crafting Table**, select onions, garlic and tomatoes, then open **Recipes**. In the example above, all three appear in Baingan Bharta. The card lists the six ingredients you still need.

- **Matching** requires every distinct product you selected. Recipes with fewer missing ingredients appear first. Turn on **Only using selected products** to see complete matches. The matcher checks ingredient names and variants, so you still need to check quantities.
- **Catalog** lets you search by name and filter by dish type, cuisine, ingredients and allergens. Allergen filters rely on the ingredient lists supplied by [TheMealDB](https://www.themealdb.com/), which can be incomplete.
- **Favorites** stores ingredients and instructions on the device. Open saved recipes offline and group them by category or cuisine.

New searches use TheMealDB. Each Crafting Table search checks up to 40 new recipes alongside saved and cached recipes. When the app reports a limited search, the count covers only the recipes it checked.

## Build and test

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
