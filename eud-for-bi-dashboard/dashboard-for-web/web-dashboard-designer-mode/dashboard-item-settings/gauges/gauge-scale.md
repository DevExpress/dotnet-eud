---
title: Gauge Scale
author: Natalia Kazakova
legacyId: 117536
---
# Gauge Scale
By default, the Gauge dashboard item automatically determines the range of the gauge scales based on the values they display.

![wdd-gauge-scale](../../../images/img125318.png)

You can override this behavior and specify maximum and minimum values on the scale. After you add the data item, open the **Scale Options** section of the [data item menu](../../ui-elements/data-item-menu.md) to customize the gauge scale.

![wdd-gauge-options](../../../images/img125312.png)

Then, set the minimum/maximum value mode to **Custom** and specify this value in the corresponding field. The image below shows a gauge with a minimum value of 1B and maximum 5B.

![wdd--gauge-custom-scale-interval](../../../images/img125319.png)

> [!NOTE]
> The scale includes the specified minimum and maximum values, but they do not necessarily correspond to the first and last ticks. The Gauge dashboard item calculates tick positions based on the item size, scale type, and other factors. As a result, the scale can start below the minimum value and end above the maximum value. Tick positions can also change when you resize the item.