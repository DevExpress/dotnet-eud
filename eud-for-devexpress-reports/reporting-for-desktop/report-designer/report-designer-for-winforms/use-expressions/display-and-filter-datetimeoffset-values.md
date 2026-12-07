---
title: Display and Filter DateTimeOffset Values
owner: Margarita Zakhodyaeva
---
# Display and Filter DateTimeOffset Values

A `DateTimeOffset` value stores a point in time and the offset from UTC that was used to record it. For example, `2026-07-15 14:30 +02:00` and `2026-07-15 21:30 +09:00` are the same point in time recorded with different UTC offsets.

Reports process `DateTimeOffset` values as follows:

* Report controls display a value with its stored offset.
* Filters, sorting, grouping, and summaries use the point in time (absolute time). The offset does not affect the result.

This topic describes how to use expressions to do the following:

* [Display DateTimeOffset values](#display-datetimeoffset-values) with the offset, in UTC, in the user's local time zone, or in a specific time zone.
* [Filter DateTimeOffset values](#filter-datetimeoffset-values) at the report level or at the data source level.
* [Group and summarize DateTimeOffset values](#group-and-summarize-datetimeoffset-values).

For the list of functions that process `DateTimeOffset` values, refer to the following topic: [Functions in Expressions](functions-in-expressions.md#date-and-time-functions).

## Display DateTimeOffset Values

### Display the Offset

Report controls include the time zone offset when displaying `DateTimeOffset` values: `7/15/2026 2:30:00 PM +02:00`. If you specify a custom format in the control's **Format String** property, include the offset using the following specifier: `zzz`.

```
{0:yyyy-MM-dd HH:mm zzz}
```

This format string displays the value as follows: `2026-07-15 14:30 +02:00`.

If an expression returns a `DateTime` value (for example, the result of the `ToDateTime()` function), the generated document displays the value without an offset. Omit the offset specifier (`zzz`) for such values. When applied to `DateTime` values, this specifier displays the offset of the computer that generates the document.

For additional information on format strings, refer to the following topic: [Format Data](../shape-report-data/format-data.md).

### Convert Values to UTC

Use UTC when users in different time zones need a common time reference to compare values.

Create a [calculated field](../shape-report-data/use-calculated-fields/calculated-fields-overview.md), set its type to **Date and Time**, and specify the following expression:

```
ToDateTime(SwitchOffset([OrderDate], 0))
```

The expression works as follows:

* `SwitchOffset()` changes the offset to `0` (UTC) and adjusts the date and time to retain the same point in time: `2026-07-15 14:30 +02:00` becomes `2026-07-15 12:30 +00:00`.
* `ToDateTime()` returns the date and time without the offset.

To retain the offset in the result, set the calculated field type to **Date and Time Offset** and use the `SwitchOffset([OrderDate], 0)` expression. The bound control displays the value with the offset. To specify a custom format, refer to the following section: [Display the Offset](#display-the-offset).

The following image displays the original *OrderDate* values, UTC values without an offset (*OrderDateUtc*), and UTC values with an offset (*OrderDateUtcOffset*):

![DateTimeOffset values converted to UTC](../../../images/dto-convert-values-to-utc.png)

### Convert Values to the User's Local Time

Use local time when users should see values in their own time zone, regardless of the time zone of the computer that generates the document.

Create a calculated field named *OrderDateLocal*, set its type to **Date and Time**, and specify the following expression:

```
UtcToLocalTime(ToDateTime(SwitchOffset([OrderDate], 0)))
```

The expression converts the value to UTC and then converts the result to local time. The `UtcToLocalTime()` function uses the time zone that the application specifies and applies the time zone's daylight saving time rules. If the application does not specify a time zone, the function uses the local time zone of the computer that generates the document.

The following image displays *OrderDate* values converted to local time:

![DateTimeOffset values in local time](../../../images/dto-convert-values-to-users-local-time.png)

### Convert Values to a Specific Time Zone

Use a specific time zone when the report displays values for a specific region (for example, a branch office), regardless of the user's location.

To convert values to a time zone, use the `ConvertToTimeZone()` function with a time zone ID. The function applies the time zone's daylight saving time rules:

```
ConvertToTimeZone([OrderDate], 'Tokyo Standard Time')
```

If you know the offset in advance and daylight saving time does not apply, use the `SwitchOffset()` function with a fixed offset. You can specify the offset as a string or as a number of minutes:

```
SwitchOffset([OrderDate], '+09:00')
```

Both functions return `DateTimeOffset` values. Set the calculated field type to **Date and Time Offset**. The bound control displays the value with the offset. To specify a custom format, refer to the following section: [Display the Offset](#display-the-offset).

The following image displays *OrderDate* values converted using the `ConvertToTimeZone()` function (*OrderDateTokyo*) and the `SwitchOffset()` function (*OrderDateTokyoFixed*). Tokyo does not observe daylight saving time, so both functions return the same values:

![DateTimeOffset values in Tokyo time](../../../images/dto-convert-values-to-specific-time-zone.png)

## Filter DateTimeOffset Values

Filters compare `DateTimeOffset` values by point in time. Report parameters do not support the `DateTimeOffset` type, so use **Date and Time** report parameters and convert their values or the field values in the filter expression.

### Filter Data at the Report Level

Specify a filter expression in the report's **Filter String** property. The report loads all data from the data source and then filters it. For additional information, refer to the following topic: [Filter Data at the Report Level](../shape-report-data/filter-data/filter-data-at-the-report-level.md).

#### Filter by the User's Local Time

Create the *OrderDateLocal* calculated field as described in the following section: [Convert Values to the User's Local Time](#convert-values-to-the-users-local-time). Create the `pFrom` and `pTo` [report parameters](../use-report-parameters/create-a-report-parameter.md) of the **Date and Time** type. Compare the calculated field with these parameters in the report's filter string:

```
[OrderDateLocal] >= ?pFrom And [OrderDateLocal] < ?pTo
```

The following image displays orders filtered by the *OrderDateLocal* field. The filter displays orders submitted on July 15 in the user's local time:

![Report filtered by local time](../../../images/dto-filter-by-users-local-time.png)

#### Filter by a Specific Offset

Use the `ToDateTimeOffset()` function to treat the value of a **Date and Time** report parameter as a value with the specified offset:

```
[OrderDate] >= ToDateTimeOffset(?pFrom, '+09:00')
```

If `pFrom` is `2026-07-15 14:00`, the filter compares values to `2026-07-15 14:00 +09:00`. You can also use this expression in a query parameter to [filter data at the data source level](#filter-data-at-the-data-source-level).

> [!NOTE]
> The `ToDateTimeOffset()` function accepts an offset in minutes or a string that contains a fixed offset (for example, `'+09:00'`). If you pass a time zone ID, the function returns an empty value.

The following image displays orders filtered by the expression listed above. The last column displays *OrderDate* values with the `+09:00` offset:

![Report filtered by a specific offset](../../../images/dto-filter-by-specific-offset.png)

#### Filter by a Fixed Date and Time

You can compare values with a fixed date and time. To do this, pass a date-time constant to the `ToDateTimeOffset()` function:

```
[OrderDate] >= ToDateTimeOffset(#2026-07-15 14:00:00#, '+09:00')
```

> [!IMPORTANT]
> Before you compare a `DateTimeOffset` field with a `DateTime` value, convert the `DateTime` value using the `ToDateTimeOffset()` function. A direct comparison (for example, `[OrderDate] >= #2026-07-15 14:00:00#`) does not filter data as expected.

### Filter Data at the Data Source Level

You can filter data on the server. To do this, bind a **Date and Time** report parameter to a `DateTimeOffset` query or stored procedure parameter. Use the `ToDateTimeOffset()` function in the query parameter expression to assign an offset to the report parameter value:

```
ToDateTimeOffset(?pFrom, '+04:00')
```

The function does not shift the time. If `pFrom` is `2026-07-15 14:00`, the query parameter value is `2026-07-15 14:00 +04:00`.

The data source returns only the filtered rows. The database can also use an index on the *OrderDate* column because the expression converts the parameter value instead of the column values.

For step-by-step instructions, refer to the following topic section: [Pass a DateTimeOffset Value to a Query Parameter](../bind-to-data/specify-query-parameters.md#pass-a-datetimeoffset-value-to-a-query-parameter).

## Group and Summarize DateTimeOffset Values

Grouping, sorting, and summary functions use the point in time of `DateTimeOffset` values:

* The `sumMin()` and `sumMax()` functions return the earliest and latest points in time.
* If you group data by a `DateTimeOffset` field, the report converts values to UTC to compare them. Values that are the same point in time fall into the same group, even if their offsets differ. For example, `2026-07-15 14:30 +02:00` and `2026-07-15 21:30 +09:00` are both `2026-07-15 12:30` in UTC, so they fall into the same group. The group header displays the offset of the first row in the group.

The following image displays orders grouped by the *OrderDate* field. Each group header displays the offset of the first row in the group:

![Orders grouped by DateTimeOffset values](../../../images/report-grouped-by-absolute-time.png)

To group data in a specific time zone, create a calculated field that converts values to that time zone and group data by this field:

* To group data by point in time and display all group headers in the same time zone, create a calculated field of the **Date and Time Offset** type with the following expression:

    ```
    ConvertToTimeZone([OrderDate], 'Tokyo Standard Time')
    ```

    Group headers display values with the `+09:00` offset regardless of the first row's offset in the group.

* To group data by day in a specific time zone, create a calculated field of the **Date and Time** type with the following expression:

    ```
    GetDate(ToDateTime(ConvertToTimeZone([OrderDate], 'Tokyo Standard Time')))
    ```

    For example, `2026-07-15 09:00 -07:00` is `2026-07-16 01:00` in Tokyo, so the record falls into the July 16 group.

For additional information on grouping and summaries, refer to the following topics:

* [Group Data](../shape-report-data/group-and-sort-data/group-data.md)
* [Calculate a Summary](../shape-report-data/calculate-summaries/calculate-a-summary.md)
