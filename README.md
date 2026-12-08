# Mexico foreclosed real estate, bank B (July 2026): sample and aggregates

6,609 offers from a bank's foreclosed-property website in Mexico (5,816 assignments of adjudication rights and 793 property sales), collected July 10, 2026, with INEGI municipality codes and quality flags. This dataset is a free trailer of that table: a 450-row sample, listing counts by state, operation and property type, and the data dictionary.

88% of the rows are rights assignments: what is offered is a legal position over a debt or an adjudication, not title to the property.

**Full dataset:** 6,609 rows in 62 columns; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-foreclosed-property-bank-b-sample) or write to contacto@noctivel.com

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 450 rows drawn at random for this copy from the full file. It is a small sample |
| `aggregates/listings_by_state_and_operation.csv` | Records per state (with INEGI state keys) and operation, counted on the full file |
| `aggregates/listings_by_state_and_type.csv` | Records per state (with INEGI state keys) and property type, counted on the full file |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## Coverage of the full file

- 6,609 offers in the 32 states, collected July 10, 2026.
- Municipality on 95.6% of rows, neighborhood on 98.0%, postal code on 83.0%, built area on 79.0% and land area on 98.9%.

## What Noctivel adds

- The same columns as the other files of Noctivel's bank and seller collection, with common vocabularies for property type, legal situation and legal stage.
- State and municipality with their official (INEGI) codes.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags on prices, areas, rooms, coordinates, neighborhood names and repeated content; rows are flagged, not removed.
- Its own row identifier; no title, description or contact columns, no names of people or offices, no street and number and none of the source's record or case numbers.

## Provenance

Noctivel collected these data on July 10, 2026 with its own software, automatically and without the source taking part, from the data interface used by the pages of a bank's foreclosed-property website. Getting them requires no account or login. There is no license or agreement with the source, and the source does not endorse this file. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- It was not checked that the inventory is complete or current. What was offered may since have been sold, withdrawn or repriced; the price is the offered one, not a closing price.
- Do not add up rows of different sources: the same property may appear in more than one, and no cross-source matching was done.
- Only 43.3% of rows have a price: the source holds a filler value or none on the rest.
- There are no coordinates, and bedrooms and bathrooms are practically absent.
- The sample has 61 of the 62 columns of the full file: it leaves out a cross-reference to another file of the same collection.
- A fixed-date file: it is not updated and there are no later deliveries.
- The sample is small: use it to see the data, not to estimate prices or shares.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented or altered.

## Citation

Noctivel (2026). Mexico foreclosed real estate, bank B: sample and aggregates. Version v2026.12.
