---
title: Map Coloring
---
# Map Coloring

The **Choropleth Map** colors its shapes based on the [provided](providing-data.md) values (for example, sales amount or population density). The map selects colors and value ranges automatically and lets you change them.

![Web Dashboard - Choropleth Map Coloring](../../../images/wdd-choropleth-map-coloring.png)

> [!NOTE]
> Settings described in this help topic apply to the **Value** map type. If the map type is **Delta**, the map colors its shapes based on the difference between actual and target values. For additional information, refer to the following topic: [Delta](delta.md).

## Palette and Scale Settings

Color settings are available in the **Value Options** section of the [data item menu](../../ui-elements/data-item-menu.md). To open this menu, click a data item in the **Maps** section.

![Value Options section in the Choropleth Map data item menu](../../../images/wdd-choropleth-map-value-options.png)

The following settings are available:

* **Color Palette** — Specifies colors used to paint map shapes.

    * **Auto** — the map uses the default palette (a gradient from blue to red).
    * **Custom** — you specify the **Start Color** and **End Color**. The map generates intermediate colors between these two colors.

        ![Choropleth Map - Custom Color Palette](../../../images/wdd-choropleth-map-custom-palette.png)

* **Scale Type** — Specifies how range boundaries are defined.

    * **Percent** — range boundaries are percentages of the range between the minimum and maximum values.
    * **Number** — range boundaries are absolute values (for example, 0, 100, and 200). To match boundaries to your data, edit them in the range table.

* **Number of Ranges** — Specifies the number of generated ranges.

* **Edit Ranges** — Specifies whether you can edit range boundaries and colors in the range table. When you set **Edit Ranges** to **On**, the **Scale Type** and **Number of Ranges** settings become unavailable to protect your edits: changing either setting would regenerate all ranges.

## Edit Color Ranges

Each range table row contains the color and corresponding range boundaries. A shape gets the row's color if its value falls into the specified boundaries. The top range ends at 100 (**Percent**) or has no upper boundary (∞, **Number**).

When **Edit Ranges** is **On**, you can do the following:

* Click a color or boundary value to change it. A boundary must stay between the adjacent boundaries.
* Click **Add** (**+**) to split the range below the selected range in half.
* Select a row and click **Delete** (trash can icon) to remove the range.

> [!IMPORTANT]
> If you set **Edit Ranges** to **Off**, your manual changes are lost.

For information on how to display a legend with color ranges, refer to the following help topic: [Legend](legend.md).
