# Massa

Massa is a recipe app. You tell it what is in your kitchen, and it sorts 1.64 million recipes by what you are missing.

**[See the project page](https://space-ind.github.io/showcase/)** for the trailer, screenshots, database schema, architecture and benchmarks.

## In short

- **Search by ingredients:** 5,566 ms down to 74 ms on the full database (PostgreSQL 17, three common ingredients). Later the search learned that cheddar counts as cheese; the page shows what that cost.
- **Data:** 1.64 million recipes and 14 million ingredient lines, imported in under eight minutes
- **App:** shopping list, your own recipes with moderation, tags, calorie estimates, offline reading, and English, Ukrainian and Russian
- **Backend:** .NET 10, ASP.NET Core Minimal API, EF Core, Dapper, Docker Compose
- **Mobile:** React Native, Expo, TypeScript
- **Quality:** 1,965 automated tests, with CI on every pull request

## About this repository

It holds only the project page: plain HTML and CSS, with no build step. To preview it, open `index.html` in a browser. The app's source code is private but available on request.

Recipes come from [RecipeNLG](https://recipenlg.cs.put.poznan.pl/) and [TheMealDB](https://www.themealdb.com/), nutrition data from [USDA FoodData Central](https://fdc.nal.usda.gov/), used for a personal, non-commercial project. The Geologica typeface is under the SIL Open Font License (`assets/geologica-LICENSE.txt`). Icons are from [Lucide](https://lucide.dev/) under the ISC License.
