# Practical Guide: Ecommerce Data Cleaning

## Download the dataset

Download the ecommerce sample dataset from
[Mock Data Faker](https://mockdatafaker.com/sample/sample-dirty-data-for-data-cleaning.html#cfg=eyJkb21haW4iOiJlY29tbWVyY2UiLCJuIjo4MDAwLCJzZWVkIjoiZGlydHktZGVtbyIsImFub21hbGllcyI6ZmFsc2UsInRyZW5kIjowLCJzZWFzb25hbGl0eSI6MSwibWVzc3kiOnRydWV9)
and save it as `ecommerce_orders.csv` in the same folder as the notebook.

## Data description

| Column | Type | Description |
|---|---|---|
| `order_date` | date | Day the order was placed. |
| `order_id` | integer | Order ID; lines in an order share it. |
| `customer_id` / `customer` | int / text | The shopper. |
| `segment` | text | RFM-style: Champion, Loyal, Regular, New, At-Risk. |
| `channel` | text | Acquisition channel. |
| `product` / `category` | text | SKU and department. |
| `quantity` / `unit_price` | number | Units and list price. |
| `discount_pct` | number | Promo or loyalty discount. |
| `line_total` | number | `quantity x price x (1 - discount)`. |
| `returned` | 0/1 | Whether the line was returned. |
| `anomaly` | 0/1 | Present with labels on; flags fraud-like orders. |

## Load the dataset

The first step is to read `ecommerce_orders.csv` into a pandas DataFrame. Open
`clean_ecommerce_orders.ipynb` with the workspace folder as the working
directory, then run its first code cell. `pd.read_csv()` parses the CSV and
returns a DataFrame, which is stored in `df` for subsequent inspection and
cleaning:

```python
import pandas as pd

df = pd.read_csv("ecommerce_orders.csv")
```

The supplied dataset loads as 8,090 rows and 14 columns. Each row represents
an order line, and the columns contain order, customer, product, pricing,
channel, and return information. Loading does not clean or modify the data;
missing values remain available to identify and handle in later steps.

The notebook checks these dimensions with `df.shape`: its first value is the
number of rows and its second value is the number of columns. For this dataset,
the output is 8,090 rows and 14 columns.

## Check the data type of each column

After checking the dataset size, inspect the pandas data type inferred for
each column:

```python
df.dtypes.to_frame(name="Data Type")
```

## Convert the ID columns to integers

The `order_id` and `customer_id` columns contain missing values, so convert
them to pandas' nullable integer type, `Int64`. Unlike the standard `int`
type, `Int64` can retain missing values:

```python
df["order_id"] = df["order_id"].astype("Int64")
df["customer_id"] = df["customer_id"].astype("Int64")

df[["order_id", "customer_id"]].dtypes
```

This changes the in-memory DataFrame and preserves the missing IDs for
handling in later cleaning steps.

## Check for duplicate rows

Use `df.duplicated()` to find rows that exactly match an earlier row across
all columns. `df.duplicated().sum()` counts repeated copies after the first
occurrence:

```python
duplicate_count = df.duplicated().sum()
print(f"Duplicate copies beyond the first occurrence: {duplicate_count}")
```

In this dataset, **94 repeated copies** were found. To remove these exact
duplicate rows while keeping each first occurrence, run:

```python
rows_before = len(df)
df = df.drop_duplicates(keep="first")
rows_removed = rows_before - len(df)

print(f"Duplicate rows removed: {rows_removed}")
print(f"Rows remaining: {len(df)}")
print(f"Duplicates remaining: {df.duplicated().sum()}")
```

This removes 94 rows, leaving 7,996 rows with no exact duplicate rows. The
change applies to the in-memory DataFrame; it does not overwrite the source
CSV.

## Check missing-value percentages by row

Calculate the percentage of missing columns for each row, then count rows
with more than 75% missing values, 50% through 60% missing values, and less
than 50% missing values:

```python
row_missing_percentage = df.isna().mean(axis=1) * 100

more_than_75_percent = row_missing_percentage > 75
between_50_and_60_percent = (
    row_missing_percentage.ge(50) & row_missing_percentage.le(60)
)
less_than_50_percent = row_missing_percentage < 50

print(f"Rows with more than 75% missing: {int(more_than_75_percent.sum())}")
print(f"Rows with 50%-60% missing: {int(between_50_and_60_percent.sum())}")
print(f"Rows with less than 50% missing: {int(less_than_50_percent.sum())}")
```

In this dataset, **0 rows** have more than 75% missing values, **0 rows**
have 50%-60% missing values, and **7,996 rows** have less than 50% missing
values. The percentages are calculated across all 14 columns in each row.

## Check missing values by column

After duplicate rows are removed, use the following to see missing values
both as a count and as a percentage of the rows remaining in `df`:

```python
missing_summary = pd.DataFrame({
    "Missing Values": df.isna().sum(),
    "Missing Percentage (%)": (df.isna().mean() * 100).round(2),
})

missing_summary
```

`isna().sum()` counts missing cells in each column. `isna().mean() * 100`
calculates the percentage using the current DataFrame row count (7,996 rows
after deduplication). This step reports missingness without changing values.

<p style="color: #1F4E79;"><strong>Note:</strong> Most columns have only a small amount of missing data, so we will not drop any columns at this stage.</p>

## Visualize missing percentages

The following horizontal bar chart compares the missing-value percentage for
each column. It uses `missing_summary`, which was calculated from the
deduplicated DataFrame:

```python
import matplotlib.pyplot as plt

missing_percentage = missing_summary["Missing Percentage (%)"].sort_values()
ax = missing_percentage.plot(
    kind="barh",
    figsize=(9, 6),
    color="#4C78A8",
)
ax.invert_yaxis()
ax.set_title("Missing Values by Column")
ax.set_xlabel("Missing values (%)")
ax.set_ylabel("Column")
ax.set_xlim(0, max(missing_percentage.max() * 1.15, 1))
plt.tight_layout()
plt.show()
```

## Check product values for missing product IDs

Check whether rows with a missing `product_id` still contain a product name.
The output reports both counts and shows up to ten examples with a product
value:

```python
missing_product_id_rows = df.loc[df["product_id"].isna()]
has_product_value = missing_product_id_rows["product"].notna()

print(f"Rows with missing product_id: {len(missing_product_id_rows)}")
print(f"Rows with a product value: {int(has_product_value.sum())}")
print(f"Rows also missing product: {int((~has_product_value).sum())}")

missing_product_id_rows.loc[has_product_value, ["product", "category"]].head(10)
```

## Fill product IDs from matching products

Use rows with a known product name and ID to build a lookup. This fills only
exact product-name matches that have one unique ID in the existing data;
missing names or ambiguous matches are left unchanged:

```python
known_product_ids = df.dropna(subset=["product", "product_id"])
product_id_counts = known_product_ids.groupby("product")["product_id"].nunique()
unambiguous_product_names = product_id_counts[product_id_counts == 1].index
product_id_lookup = (
    known_product_ids[known_product_ids["product"].isin(unambiguous_product_names)]
    .drop_duplicates("product")
    .set_index("product")["product_id"]
)

missing_product_id_mask = df["product_id"].isna()
product_id_candidates = df.loc[missing_product_id_mask, "product"].map(product_id_lookup)
matched_product_ids = product_id_candidates.notna()
df.loc[product_id_candidates.index[matched_product_ids], "product_id"] = (
    product_id_candidates.loc[matched_product_ids]
)

print(f"Product IDs filled from exact product matches: {int(matched_product_ids.sum())}")
print(f"Product IDs still missing: {int(df['product_id'].isna().sum())}")
```

In this dataset, **203 IDs** can be filled from existing product-name matches.
The remaining **9** are left missing because their product name is either
missing or has no known product ID elsewhere in the table; these need a
trusted catalog lookup rather than an invented ID.

## Remove rows with unresolved product IDs

Remove rows that still have no product ID after matching:

```python
rows_before_product_id_cleanup = len(df)
df = df.dropna(subset=["product_id"])
rows_removed_for_missing_product_id = rows_before_product_id_cleanup - len(df)

print(f"Rows removed because product_id is missing: {rows_removed_for_missing_product_id}")
print(f"Rows remaining: {len(df)}")
print(f"Missing product_id values remaining: {int(df['product_id'].isna().sum())}")
```

For this dataset, this removes the remaining 9 rows, leaving 7,987 rows with
no missing `product_id`. This only changes the in-memory DataFrame; it does
not modify the source CSV.

## Check for missing product values

After removing rows without a product ID, check how many rows still have a
missing product name and what percentage of the remaining data they
represent:

```python
missing_product_rows = df.loc[df["product"].isna()]
missing_product_count = len(missing_product_rows)
missing_product_percentage = (missing_product_count / len(df) * 100) if len(df) else 0

print(f"Missing product values: {missing_product_count}")
print(f"Percentage of remaining rows: {missing_product_percentage:.2f}%")
missing_product_rows[["product_id", "category"]].head(10)
```

After the product-ID cleanup, **215 product values are missing** (**2.69%**
of the 7,987 remaining rows).

## Fill missing product names from matching IDs

Some product IDs are associated with multiple product names in the table.
The lookup therefore uses both `product_id` and `category`, and fills a name
only when that pair maps to exactly one known product:

```python
known_product_rows = df.dropna(subset=["product_id", "category", "product"])
product_name_counts = known_product_rows.groupby(["product_id", "category"])["product"].nunique()
unique_product_keys = product_name_counts[product_name_counts == 1].index
unique_product_rows = known_product_rows.set_index(["product_id", "category"]).loc[unique_product_keys]
product_lookup = (
    unique_product_rows.reset_index()
    .drop_duplicates(["product_id", "category"])
    .set_index(["product_id", "category"])["product"]
)

missing_product_rows = df.loc[df["product"].isna()]
missing_product_keys = pd.MultiIndex.from_frame(missing_product_rows[["product_id", "category"]])
product_candidates = pd.Series(
    missing_product_keys.map(product_lookup),
    index=missing_product_rows.index,
)
matched_product_names = product_candidates.notna()
df.loc[product_candidates.index[matched_product_names], "product"] = (
    product_candidates.loc[matched_product_names]
)

print(f"Product values filled from unambiguous matches: {int(matched_product_names.sum())}")
print(f"Product values still missing: {int(df['product'].isna().sum())}")
```

In this dataset, **7 product names** have an unambiguous ID-and-category
match. The remaining **208** are left missing rather than assigning a
potentially incorrect name.

## Label remaining missing products

Replace any remaining missing product names with the explicit placeholder
`Unknown Product`:

```python
unknown_product_count = int(df["product"].isna().sum())
df["product"] = df["product"].fillna("Unknown Product")

print(f"Product values labeled Unknown Product: {unknown_product_count}")
print(f"Missing product values remaining: {int(df['product'].isna().sum())}")
```

For this dataset, this labels 208 product values as `Unknown Product` and
leaves no missing values in the `product` column. The original CSV remains
unchanged.

## Check for missing quantity values

Count missing quantities and calculate what percentage of the remaining
rows they represent:

```python
missing_quantity_rows = df.loc[df["quantity"].isna()]
missing_quantity_count = len(missing_quantity_rows)
missing_quantity_percentage = (missing_quantity_count / len(df) * 100) if len(df) else 0

print(f"Missing quantity values: {missing_quantity_count}")
print(f"Percentage of remaining rows: {missing_quantity_percentage:.2f}%")
missing_quantity_rows[["order_id", "product_id", "product", "quantity"]].head(10)
```

In the cleaned DataFrame, **223 quantity values are missing** (**2.79%** of
the 7,987 remaining rows). This step only checks and displays the missing
values; it does not fill or remove them.

## Fill missing quantities with the product mean

Fill a missing quantity using the mean for that product. Do not combine rows
with the `Unknown Product` placeholder, since they may represent different
products. If a product has no observed quantities, its mean is unavailable
and its missing value is left unchanged:

```python
quantity_missing_mask = df["quantity"].isna()
quantity_product_means = df.groupby("product")["quantity"].transform("mean")
fillable_quantity_mask = (
    quantity_missing_mask
    & df["product"].ne("Unknown Product")
    & quantity_product_means.notna()
)

quantity_imputed_count = int(fillable_quantity_mask.sum())
df.loc[fillable_quantity_mask, "quantity"] = quantity_product_means[fillable_quantity_mask]

print(f"Quantities filled with their product mean: {quantity_imputed_count}")
print(f"Quantity values still missing: {int(df['quantity'].isna().sum())}")
```

For this dataset, **218 quantities** can be filled from their product mean.
Five remain missing: four are labeled `Unknown Product`, and one named
product has no non-missing quantity values from which to calculate a mean.

## Replace missing channel values

Replace missing values in `channel` with `Other` and verify the result:

```python
missing_channel_count = int(df["channel"].isna().sum())
df["channel"] = df["channel"].fillna("Other")

print(f"Missing channel values replaced with Other: {missing_channel_count}")
print(f"Missing channel values remaining: {int(df['channel'].isna().sum())}")
```

In this dataset, **227 channel values** are replaced with `Other`; no missing
channel values remain. The change is applied to the in-memory DataFrame.