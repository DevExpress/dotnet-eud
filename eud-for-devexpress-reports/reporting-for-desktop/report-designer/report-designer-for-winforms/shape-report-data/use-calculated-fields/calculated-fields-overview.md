---
title: Calculated Fields Overview
author: Anna Gubareva
---
# Calculated Fields Overview

Calculated fields allow you to pre-process a report's input data, based on a certain expression. So, using calculated fields allows you to apply complex expressions to one or more data fields that are obtained from your report's underlying data source. Moreover, you can both [group](../../shape-report-data/group-and-sort-data/group-data.md) and [sort](../../shape-report-data/group-and-sort-data/sort-data.md) your report data based on a calculated field's value.

## <a name="overview"></a>Calculated Fields Overview

To create a calculated field, switch to the [Field List](../../report-designer-tools/ui-panels/field-list.md), right-click any item inside the data source and select **Add Calculated Field**.

![](../../../../images/eurd-win-add-calculated-field.png)

 Right-click the calculated field in the **Field List** and select **Edit Expression**. Alternatively, you can select the calculated field, and in the [Property Grid](../../report-designer-tools/ui-panels/property-grid-tabbed-view.md), click the **Expression** property's ellipsis button.

![](../../../../images/eurd-win-calculated-field-eidt-expression.png)

In the invoked **Expression Editor**, construct the required expression. You can use data fields, [report parameters](../../use-report-parameters.md), predefined constants as well as various date-time, logical, math and string functions. See the next document section for more information about expression syntax.

![](../../../../images/eurd-win-calculated-field-expression.png)

> [!NOTE]
> The Expression Editor displays only those data fields that are obtained from a data source specified by the calculated field's **Data Source** and **Data Member** property values.

The report's **Calculated Fields** property provides access to the calculated field collection.

![](../../../../images/eurd-win-calculated-field-collection-editor.png)

You can click the **Add Calculated Field** button in the [Toolbar](../../report-designer-tools/ui-panels/toolbar.md)'s **Home** tab to invoke the **Calculated Field Collection Editor**.

![](../../../../images/eurd-win-calculated-field-add-via-toolbar.png)

You can drag the calculated field from the **Field List** onto the required band like an ordinary data field. 

![](../../../../images/eurd-win-calculated-field-drop-onto-band.png)

You can also group and sort your report data based on the calculated field values.

> [!Tip]
> Calculated fields are defined and persisted at the report level, independent of the underlying data source. They remain part of the report even if you recreate or replace the data source. If a calculated field references a data member that no longer exists in the updated schema, you must update its expression to align with the new structure.

## <a name="syntax"></a>Expression Syntax
A data field is inserted into the expression's text using its name in **[**square brackets**]**, and parameters are inserted using a question mark before their names.

A calculated field's expression can evaluate the values of other calculated fields if you make sure to avoid circular references.

Date-time constants must be wrapped in hashtags (**#**) (e.g., **[OrderDate] >= #1/1/2009#**). To represent a null reference (one that does not refer to any object), use a question mark (e.g., **[Region] != ?**). To denote strings, use apostrophes (**'**), otherwise an error will occur.

To embed an apostrophe into an expression's text, it should be preceded by another apostrophe (e.g., **'It''s sample text'**).

The type of a value returned by a calculated field is defined by its **Field Type** property.

If a calculated field expression involves the use of different types, it is necessary to convert them to the same type (e.g., **Max(ToDecimal([Quantity]),[UnitPrice])**)

A calculated field can return a `DateTimeOffset` value. To enable this behavior, set the field type to **Date and Time Offset**. If the expression returns a value of another type (for example, `DateTime`), convert the value explicitly. Otherwise, the calculated field returns an empty value.

The `ToDateTimeOffset` function retains the date and time and attaches the specified offset (in minutes or as a string such as `'+04:00'`). For example, the following expression converts `10:00 +00:00` to `10:00 +04:00`:

```
ToDateTimeOffset([OrderDate], 240)
```

To retain the point in time and change the offset, use the `SwitchOffset` function. The following expression converts `10:00 +00:00` to `14:00 +04:00`:

```
SwitchOffset([OrderDate], 240)
```

For additional information, refer to the following topic: [Display and Filter DateTimeOffset Values](../../use-expressions/display-and-filter-datetimeoffset-values.md).

Although a value that is returned by a calculated field is usually converted to a string (to be displayed in a text-aware report control), it can return a value of any kind. For example, if a database field contains an image, you can set a calculated field's expression to "=...", after which this calculated field can be bound to the [Picture Box](../../use-report-elements/use-basic-report-controls/picture-box.md) control.

To construct a valid aggregate expression, use the following format, which consists of four parts.

_[\<Collection>][\<Condition>].\<Aggregate>(\<Expression>)_

* _\<Collection>_ - Specifies a collection against which an aggregated value should be calculated. It can be the relationship name in a case of a master-detail relationship, or the name of a collection property exposed by the target class. For example, _[CategoriesProducts][[CategoryId]>5].Count()_. Empty brackets [] indicate the root collection.
* _\<Condition>_ - Specifies a condition defining which records should participate in calculating an aggregate function. To obtain an aggregated value against all records, delete this logical clause along with square brackets (for example, _[].Count()_).
* _\<Aggregate>_ - Specifies one of the available aggregate functions.
* _\<Expression>_ - Specifies an expression evaluating values to be used to perform calculation. For example, _[][[CategoryID] > 5].Sum([UnitPrice]*[Quantity])_. The **Count** function does not require field values to count the records, so leave the round brackets empty for this function.

You can refer to the currently processed group using the Parent Relationship Traversal Operator ('^'). This allows you to calculate aggregates within groups using expressions like the following: _[][[^.CategoryID] == [CategoryID]].Sum([UnitPrice])_.

For more information, see [Expression Language](../../use-expressions/expression-language.md).

## <a name="examples"></a>Examples
The following tutorials demonstrate the use of calculated fields in various environments:

* [Calculate an Aggregate Function](calculate-an-aggregate-function.md)
* [Calculate a Weighted Average Function](../calculate-summaries/calculate-a-weighted-average.md)
* [Sort Data by a Custom Field](../../shape-report-data/group-and-sort-data/sort-data-by-a-custom-field.md)
* [Group Data by a Custom Field](../../shape-report-data/group-and-sort-data/group-data-by-a-custom-field.md)