---
title: Hazardous goods handling
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# How to handle hazardous goods shipments

This page explains how to send hazardous goods (dangerous goods) and special substances such as dry ice or lithium batteries to Carrier Connect via the API, and which rules Carrier Connect checks before a label can be created.

For general information about hazardous goods handling in the Carrier Connect user interface, see:

* <Anchor label="Understanding and enabling hazardous goods handling with Carrier Connect" target="_blank" href="https://docs.aeb.com/doc/cm-620065803-801708043-en-US/t-801708043-667083787-en-US">Understanding and enabling hazardous goods handling with Carrier Connect</Anchor> [<Anchor label="German version" target="_blank" href="https://docs.aeb.com/doc/cm-620065803-801708043-de-DE/t-801708043-667083787-de-DE">German version</Anchor>]
* <Anchor label="Marking hazardous goods packages and creating new hazardous goods items in Carrier Connect" target="_blank" href="https://docs.aeb.com/doc/cm-620065803-801708043-en-US/t-801708043-673169163-en-US">Marking hazardous goods packages and creating new hazardous goods items in Carrier Connect</Anchor> [<Anchor label="German version" target="_blank" href="https://docs.aeb.com/doc/cm-620065803-801708043-de-DE/t-801708043-673169163-de-DE">German version</Anchor>]

## Overview

Hazardous goods data is sent on two levels:

| Level | Where in the API | What it says |
| --- | --- | --- |
| Item | `shipment.items[].hazardousGoodsItems[]` | The hazardous substance itself: UN number, class, regulation, quantities, special substance type, … |
| Package | `shipment.packages[].hazardousGoodsData.hazardousGoodsType` | What kind of hazardous goods the package contains: `NORMAL`, `LQ`, `EQ`, `SPECIAL_SUBSTANCE`, … |

The two levels are **not derived from each other**. If you send hazardous goods items, you also have to set the matching hazardous goods type on every package that contains them, and you have to assign the items to those packages (see [Packing Items](doc:packing-items)).

## 1. Check carrier support and enable hazardous goods handling

If the carrier does not support hazardous goods, or hazardous goods shipping is not enabled, a shipment containing hazardous goods gets the message *"The carrier does not support hazardous goods."* and cannot be completed.

1. **Check what is implemented for your carrier.** Whether hazardous goods are implemented for a carrier, and which ones, is listed in the <Anchor label="Carrier Connect service description" target="_blank" href="https://carrier-documentation.app.aeb.com/ui/carrier-documentation/">Carrier Connect service description</Anchor>. Select the carrier and go to the section *Hazardous goods*. For each hazardous goods regulation (for example IATA or ADR) it lists:

   * the scope that can be processed: hazardous goods, excepted quantity (EQ), limited quantity (LQ) and special substances such as lithium batteries;
   * the hazardous goods that have **not** been implemented;
   * the supported special regulations, if any.

   Example: for *Dachser Road Freight Europe* under ADR, hazardous goods, EQ, LQ and lithium batteries are implemented; genetically modified organisms, radioactive and biological substances and dry ice are not. Supported special regulations: 188, 283, 371, 594.

   Only send hazardous goods that are implemented for the carrier and regulation you use.

2. **Enable hazardous goods shipping in the carrier configuration.** *Hazardous goods handling* must be set to *Hazardous goods shipping*.

<Image border={false} src="https://files.readme.io/3c5357f6983bbcd0a697953378b201b8d28eacd4b8e233debf33f042bf89f03e-image.png" />

## 2. How Carrier Connect classifies hazardous goods

* **An item is a hazardous goods item as soon as `hazardousGoodsItems` contains at least one entry.** There is no separate flag on the item. An empty array (`"hazardousGoodsItems": []`) does not create any hazardous goods data.
* **Special substance or hazardous goods?** An entry whose `specialSubstanceType` is set (`DRY_ICE`, `LITHIUM_BATTERY`, `BIOLOGICAL_SUBSTANCE`, `RADIOACTIVE_SUBSTANCE`, `GENETICALLY_MODIFIED_ORGANISM`) counts as a *special substance*. If `specialSubstanceType` is empty or `NONE`, the entry counts as *hazardous goods*.
* **Shipment flags are calculated, not sent.** Carrier Connect sets `isHazardousGoodsShipment` and `isContainingSpecialSubstances` on the shipment based on the hazardous goods items and the package hazardous goods types. You cannot set these flags in a request. They are returned in the shipment data.
* **`isNotRegulated` is currently ignored.** Setting it to `true` does not remove the hazardous goods classification. For non-regulated material, do not send a `hazardousGoodsItems` entry.
* The same rules apply to items you add later with [processShipment](https://transport-freight-management.docs.developers.aeb.com/reference/processshipment).

## 3. Package level

Every package that contains hazardous goods needs a hazardous goods type:

```json
{
  "shipment": {
    "packages": [
      {
        "packageTransactionId": "PKG_1",
        "hazardousGoodsData": {
          "hazardousGoodsType": "NORMAL"
        }
      }
    ]
  }
}
```
```xml
<shipment>
    <packages>
        <packageTransactionId>PKG_1</packageTransactionId>
        <hazardousGoodsData>
            <hazardousGoodsType>NORMAL</hazardousGoodsType>
        </hazardousGoodsData>
    </packages>
</shipment>
```

Available package hazardous goods types:

| Value | Meaning |
| --- | --- |
| `NONE` | No hazardous goods (default) |
| `NORMAL` | Fully regulated hazardous goods |
| `LQ` | Limited quantities |
| `EQ` | Excepted quantities |
| `SPECIAL_SUBSTANCE` | Special substance, e.g. dry ice or lithium batteries |
| `US_SMALL_QUANTITY` | Small quantity regulated materials – only relevant for US carriers |
| ~~`ORMD`~~ | No longer supported. The value is rejected with a warning. |

Optionally, `hazardousGoodsData.hazardQValue` carries the Q value according to IATA-DGR.

## 4. Item level

The hazardous goods data itself is sent per item in `hazardousGoodsItems`. Refer to the <Anchor label="createShipment reference" target="_blank" href="https://transport-freight-management.docs.developers.aeb.com/reference/createshipment">createShipment reference</Anchor> for all available fields.

* `hazardRegulation` is mandatory (`ADR`, `ADG`, `NZDG`, `IATA`, `IMDG`, `TDG`, `CFR`).
* `unNumber`, `hazardClass` and `packagingGroup` are strings – send `"1263"`, `"3"`, `"II"`, not numbers.
* Which further fields are required depends on the hazardous goods scenario and on the carrier. Consult your carrier contact to determine the exact fields required for transmission.
* Carrier-specific data (for example a carrier's own hazardous goods number) is sent in `hazardousGoodsItems[].additionalValues`. Only field names that are configured as additional values for the carrier are accepted.

### Item hazardous goods type

Each hazardous goods item can have its own `hazardousGoodsType` (`UNDEFINED`, `NORMAL`, `EQ`, `LQ`, `US_SMALL_QUANTITY`).

* **`UNDEFINED` (default): the type of the package the item is packed in applies.** This is the recommended setting if all hazardous goods in a package are of the same type.
* Set an explicit type only if a package contains hazardous goods of different types, for example a `NORMAL` package that also contains an `EQ` item.
* ~~`US_ORMD`~~ is no longer supported and is rejected with a warning.

## 5. Compatibility of package type and packed items

Before a label is created, Carrier Connect checks that each package's hazardous goods type matches the hazardous goods items packed in it. If it does not, the package gets the message *"Hazardous goods type not valid."* (or, for type `NONE`, *"The value "No hazardous goods" is not allowed for field 'Hazardous goods type'."*) and no label is created.

The check uses the **effective type** of each packed hazardous goods item:

* special substance – if `specialSubstanceType` is set;
* otherwise the item's own `hazardousGoodsType`;
* or, if that is `UNDEFINED`, the package's type.

✓ = valid ✗ = error

| Packed hazardous goods (effective type) | `NONE` | `NORMAL` | `LQ` | `EQ` | `SPECIAL_SUBSTANCE` |
| --- | :-: | :-: | :-: | :-: | :-: |
| none | ✓ | ✓ ¹ | ✓ ¹ | ✓ ¹ | ✓ ¹ |
| NORMAL only | ✗ | ✓ | ✗ | ✗ | ✗ |
| LQ only | ✗ | ✗ | ✓ | ✗ | ✗ |
| EQ only | ✗ | ✗ | ✗ | ✓ | ✓ |
| Special substance only | ✗ | ✗ | ✗ | ✗ | ✓ |
| NORMAL + LQ | ✗ | ✓ | ✗ | ✗ | ✗ |
| NORMAL + EQ | ✗ | ✓ | ✗ | ✗ | ✗ |
| NORMAL + special substance | ✗ | ✓ | ✗ | ✗ | ✗ |
| NORMAL + LQ + EQ (+ special substance) | ✗ | ✓ | ✗ | ✗ | ✗ |
| LQ + EQ | ✗ | ✗ | ✓ | ✗ | ✗ |
| EQ + special substance | ✗ | ✗ | ✗ | ✗ | ✓ |
| LQ + special substance | ✗ | ✗ | ✗ | ✗ | ✗ |

¹ Error *"Enter at least one hazardous goods item and assign it to the package."* for carriers that require hazardous goods items to be assigned to packages.

In short:

* A `NORMAL` package must contain at least one fully regulated item. It may also contain LQ, EQ and special substance items.
* An `LQ` package may contain LQ items, and EQ items only together with at least one LQ item.
* An `EQ` package may contain only EQ items.
* A `SPECIAL_SUBSTANCE` package may contain only special substances, optionally together with EQ items. **An EQ item in a `SPECIAL_SUBSTANCE` package needs the explicit item type `EQ`.** With `UNDEFINED` it takes over the package type and is rejected.
* A package containing hazardous goods must never have the type `NONE`.

**Shipment-level check.** Depending on the carrier, at least one package must have a hazardous goods type other than `NONE`. Otherwise the shipment gets the message *"At least one package must be marked as hazardous goods or hazardous goods items must be removed."* This check is skipped for accounts with single package handling.

## 6. Examples

### Fully regulated hazardous goods

One item with paint (UN 1263) packed into one `NORMAL` package:

```json
{
  "shipment": {
    "items": [
      {
        "itemTransactionId": "ITEM_1",
        "description": "Paint",
        "quantity": { "value": 4, "unit": "PCE" },
        "grossWeight": { "value": 12, "unit": "kg" },
        "hazardousGoodsItems": [
          {
            "unNumber": "1263",
            "hazardRegulation": "ADR",
            "technicalName": "Paint",
            "hazardClass": "3",
            "packagingGroup": "II",
            "hazardWeight": { "value": 10, "unit": "kg" },
            "numberOfPackages": 1,
            "packageTypeIdentCode": "4G"
          }
        ]
      }
    ],
    "packages": [
      {
        "packageTransactionId": "PKG_1",
        "packageTypeIdentCode": "BOX",
        "grossWeight": { "value": 12, "unit": "kg" },
        "hazardousGoodsData": { "hazardousGoodsType": "NORMAL" },
        "containedItems": [
          { "itemTransactionId": "ITEM_1", "quantityValue": 4 }
        ]
      }
    ]
  }
}
```
```xml
<shipment>
    <items>
        <itemTransactionId>ITEM_1</itemTransactionId>
        <description>Paint</description>
        <quantity><value>4</value><unit>PCE</unit></quantity>
        <grossWeight><value>12</value><unit>kg</unit></grossWeight>
        <hazardousGoodsItems>
            <unNumber>1263</unNumber>
            <hazardRegulation>ADR</hazardRegulation>
            <technicalName>Paint</technicalName>
            <hazardClass>3</hazardClass>
            <packagingGroup>II</packagingGroup>
            <hazardWeight><value>10</value><unit>kg</unit></hazardWeight>
            <numberOfPackages>1</numberOfPackages>
            <packageTypeIdentCode>4G</packageTypeIdentCode>
        </hazardousGoodsItems>
    </items>
    <packages>
        <packageTransactionId>PKG_1</packageTransactionId>
        <packageTypeIdentCode>BOX</packageTypeIdentCode>
        <grossWeight><value>12</value><unit>kg</unit></grossWeight>
        <hazardousGoodsData>
            <hazardousGoodsType>NORMAL</hazardousGoodsType>
        </hazardousGoodsData>
        <containedItems>
            <itemTransactionId>ITEM_1</itemTransactionId>
            <quantityValue>4</quantityValue>
        </containedItems>
    </packages>
</shipment>
```

### Special substance (dry ice)

Dry ice is a special substance. The package containing it must have the type `SPECIAL_SUBSTANCE`. `NORMAL` would be rejected because the package contains no fully regulated hazardous goods.

```json
{
  "shipment": {
    "items": [
      {
        "itemTransactionId": "ITEM_2",
        "description": "Frozen samples with dry ice",
        "quantity": { "value": 1, "unit": "PCE" },
        "grossWeight": { "value": 25, "unit": "kg" },
        "hazardousGoodsItems": [
          {
            "unNumber": "1845",
            "hazardRegulation": "IATA",
            "technicalName": "Dry Ice",
            "hazardClass": "9",
            "hazardWeight": { "value": 20, "unit": "kg" },
            "numberOfPackages": 1,
            "packageTypeIdentCode": "4G",
            "specialSubstanceType": "DRY_ICE"
          }
        ]
      }
    ],
    "packages": [
      {
        "packageTransactionId": "PKG_2",
        "packageTypeIdentCode": "BOX",
        "grossWeight": { "value": 25, "unit": "kg" },
        "hazardousGoodsData": { "hazardousGoodsType": "SPECIAL_SUBSTANCE" },
        "containedItems": [
          { "itemTransactionId": "ITEM_2", "quantityValue": 1 }
        ]
      }
    ]
  }
}
```
```xml
<shipment>
    <items>
        <itemTransactionId>ITEM_2</itemTransactionId>
        <description>Frozen samples with dry ice</description>
        <quantity><value>1</value><unit>PCE</unit></quantity>
        <grossWeight><value>25</value><unit>kg</unit></grossWeight>
        <hazardousGoodsItems>
            <unNumber>1845</unNumber>
            <hazardRegulation>IATA</hazardRegulation>
            <technicalName>Dry Ice</technicalName>
            <hazardClass>9</hazardClass>
            <hazardWeight><value>20</value><unit>kg</unit></hazardWeight>
            <numberOfPackages>1</numberOfPackages>
            <packageTypeIdentCode>4G</packageTypeIdentCode>
            <specialSubstanceType>DRY_ICE</specialSubstanceType>
        </hazardousGoodsItems>
    </items>
    <packages>
        <packageTransactionId>PKG_2</packageTransactionId>
        <packageTypeIdentCode>BOX</packageTypeIdentCode>
        <grossWeight><value>25</value><unit>kg</unit></grossWeight>
        <hazardousGoodsData>
            <hazardousGoodsType>SPECIAL_SUBSTANCE</hazardousGoodsType>
        </hazardousGoodsData>
        <containedItems>
            <itemTransactionId>ITEM_2</itemTransactionId>
            <quantityValue>1</quantityValue>
        </containedItems>
    </packages>
</shipment>
```

> 📘 Package type identcodes (`BOX`, `4G`) and quantity units depend on your master data. Replace them with the values configured in your system.

## 7. Invalid values are ignored with a warning

If a code field contains an unknown value, Carrier Connect does **not** reject the request. It ignores the value and returns a warning in the response `messages`. This applies, for example, to `hazardRegulation`, `hazardClass`, `hazardousGoodsType`, `specialSubstanceType` and `transportCategory`. Always check the response messages: a typo can otherwise lead to incomplete hazardous goods data or to one of the errors described above.

## Troubleshooting

| Message | Cause | Solution |
| --- | --- | --- |
| The carrier does not support hazardous goods. | Hazardous goods are not implemented for the carrier, or hazardous goods shipping is not enabled in the carrier configuration. | Check the carrier in the service description and enable hazardous goods shipping (see section 1), or remove the hazardous goods items. |
| Hazardous goods type not valid. | The package type does not match the packed hazardous goods, e.g. a `NORMAL` package that contains only dry ice. | Set the package type according to the matrix in section 5. |
| The value "No hazardous goods" is not allowed for field 'Hazardous goods type'. | A package with type `NONE` (or without `hazardousGoodsData`) contains hazardous goods items. | Set `hazardousGoodsData.hazardousGoodsType` on this package according to section 5. |
| Enter at least one hazardous goods item and assign it to the package. | The package has a hazardous goods type, but no hazardous goods item is packed in it, and the carrier requires packed hazardous goods items. | Assign the hazardous goods item via `containedItems`, or set the package type to `NONE`. |
| At least one package must be marked as hazardous goods or hazardous goods items must be removed. | The shipment contains hazardous goods, but all packages have the type `NONE`. | Set `hazardousGoodsData.hazardousGoodsType` on the packages that contain the hazardous goods. |
| The shipment cannot be completed because there are hazardous goods items not or not completely assigned to packages. … | The carrier requires hazardous goods items to be assigned to packages. | Assign the full quantity of each hazardous goods item to packages. |
