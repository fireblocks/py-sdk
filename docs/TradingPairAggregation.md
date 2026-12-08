# TradingPairAggregation

Dimension along which trading pairs are collapsed into one entry. Combine values by repeating the `aggregateBy` query parameter.   - `ACCOUNT`: one entry per pair across a provider's accounts.   - `PROVIDER`: one entry per pair across providers. Implies `ACCOUNT` (an account belongs to exactly one provider), so `PROVIDER` alone behaves as `PROVIDER` + `ACCOUNT`.   - `BASE_ASSET`: groups the base leg by `baseSymbol` instead of `baseAssetId` + `baseChain`.   - `QUOTE_ASSET`: groups the quote leg by `quoteSymbol` instead of `quoteAssetId` + `quoteChain`. 

## Enum

* `ACCOUNT` (value: `'ACCOUNT'`)

* `PROVIDER` (value: `'PROVIDER'`)

* `BASE_ASSET` (value: `'BASE_ASSET'`)

* `QUOTE_ASSET` (value: `'QUOTE_ASSET'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


