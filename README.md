# AccountY (Budget-app)

AccountY tracks budgets and expense transactions on Android. Its currency converter requests published exchange rates over the network.

## Build and use

Open the project root in Android Studio with SDK 34 installed. Sync Gradle and run the app on an emulator or device at API 25 or later. To build a debug APK from the root, run `./gradlew assembleDebug` or `.\gradlew.bat assembleDebug` on Windows.

Create a budget, record an expense and review the transaction list. For conversion, choose the source and destination currencies and enter an amount.

## Storage and exchange rates

The budgeting code uses a SQLite helper. The currency module includes Room for rate records and Retrofit with Gson for network requests. Conversion depends on a response containing the requested rate. Check the provider's response format against `CurrencyApiResponse.kt` if rates are unavailable. Live conversion and offline fallback have not been verified.

Currency data is provided by the open source [`@fawazahmed0/currency-api`](https://github.com/fawazahmed0/currency-api), accessed via jsDelivr CDN:

`https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/`

## A sample budgeting session

1. Open the management screen and review the available categories and tags. A category identifies the budget, while a tag adds detail to an individual transaction.
2. In the budgets screen, choose a category such as Food and set a limit of 100. Reopen the entry to check the stored limit, then try changing it.
3. Add a transaction for 12.50 under Food, choose a tag such as Groceries and enter a short note. Check that the transaction list shows the correct category and tag.
4. Close and reopen the app to check local persistence. Delete the test transaction when finished.
5. For a separate conversion, enter an amount and select two currencies. A failed rate lookup should be investigated independently of the local budgeting records.

## How data moves through AccountY

| Area | Source | Behavior |
| --- | --- | --- |
| Categories and tags | `ManageActivity.kt` | Loads and adds entries for the selected management tab. |
| Budget limits | `BudgetsActivity.kt` | Resolves category names to IDs and supports adding, editing and deleting limits. |
| Expenses | `TransactionsActivity.kt` | Stores amounts, category and tag references, transaction timing and notes. |
| Local records | `DatabaseHelper.kt` | Creates SQLite tables and inserts example categories and tags. |
| Currency requests | `CurrencyApiService.kt`, `RetrofitClient.kt` | Requests a JSON document using the selected base currency. |
| Conversion | `CurrencyViewModel.kt` | Looks up the target currency in the response and multiplies its rate by the entered amount. |

## If a conversion fails

The converter lowercases currency codes and expects a map called `rates`. When a request succeeds but the app cannot find a rate, compare the response shape with `CurrencyApiResponse.kt`. A successful HTTP request alone does not guarantee that the JSON maps to the Kotlin model.

The Room database and DAO are separate from the SQLite budgeting helper. The presence of rate storage does not guarantee that a conversion will succeed without network access.
