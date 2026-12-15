---
title: Identifiers, References and Additional Fields
excerpt: >-
  Where to find the codes for carriers, services, value-added services, info
  texts and additional fields, and how to transmit references.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<HTMLBlock>{`
<style>
  span.cm-s-neo {
    background-color: #f2f2f2;
    color: red;
  }
</style>
`}</HTMLBlock>

# Overview

Most fields on this page only accept values that are defined in the carrier configuration in Carrier Connect. You find all of them under **Master data > Carrier configurations**:

| Field | German term | Where to find the value |
| --- | --- | --- |
| `carrierIdentCode` | Dienstleister | Column **ID** in the list of carrier configurations |
| `serviceCode` | Service | Tab **Services**, column **ID** |
| `valueAddedServices` > `identCode` | Zusatzleistungen | Tab **Value-added services**, column **ID** |
| `carrierInfoTexts` > `identCode` | Hinweistexte | Tab **Info texts**, column **Name** (part before the hyphen) |
| `additionalValues` > `fields` > `name` | Zusatzfelder | Tab **Additional values**, column **ID** |
| `referencesTexts` > `type` | Referenztexte | Fixed list in the <a href="https://transport-freight-management.docs.developers.aeb.com/reference/createshipment" target="_blank">API Reference</a>, not in the carrier configuration |

> 📘 Check the warnings in the response
>
> If a value-added service or info text code does not match an active entry in the carrier configuration, Carrier Connect ignores the entry and returns a warning; the shipment is still processed. For an additional field that the carrier does not know, or whose value does not match the field's data type, Carrier Connect also returns a warning. Check the warnings in the response to make sure every code was applied as intended.

# Carrier Identifiers: carrierIdentCode

```json
"shipment": {
    "...":"...",
    "carrierIdentCode": "UPS",
}
```
```xml
<shipment>
  <...></...>
  <carrierIdentCode>UPS</carrierIdentCode>
</shipment>
```

Each carrier is assigned a unique code within Carrier Connect. You can find the *carrierIdentCode* in Carrier Connect under **Master data > Carrier configurations** in the column **ID**:

<Image align="center" src="https://files.readme.io/540f1e27d8720380c610fcb1b84b8cd6f8fb47acf6dd4c16e3ea01d491dac48e-image.png" />

# Service Identifiers: serviceCode

```json
"shipment": {
    "...":"...",
    "serviceCode": "UPS_EXPR",
}
```
```xml
<shipment>
  <...></...>
  <serviceCode>UPS_EXPR</serviceCode>
</shipment>
```

Services offered by carriers, such as express delivery or standard shipping, have specific codes. In Carrier Connect go to **Master data > Carrier configurations**. Open the desired carrier and choose the tab **Services**. You can find the *serviceCode* in the column **ID**:

<Image align="center" src="https://files.readme.io/9ba3e534aa24983b0055957fddc29991b856c8e01c59ae59d5261f1056fcee8d-image.png" />

# Value-Added Services: valueAddedServices

<Callout icon="💡" theme="default">
  ### German: Zusatzleistungen
</Callout>

Value-added services are additional services, like saturday delivery or a return service, that can be combined with the service of a carrier. They often cause additional costs with the carrier. For details, please check with your carrier contact.

```json
"shipment": {
    "...":"...",
    "valueAddedServices": [
      {
        "identCode": "COD"
      }
    ]
}
```
```xml
<shipment>
  <...></...>
  <valueAddedServices>
    <identCode>COD</identCode>
  </valueAddedServices>
</shipment>
```

In Carrier Connect go to **Master data > Carrier configurations**. Open the relevant carrier and choose the tab **Value-added services**. You can find the right *identCode* in the column **ID**:

![](https://files.readme.io/d0b1a481befa7bacfbc48b877c75d1387fd57764cba5887e6dba181c4cc183ec-image.png)

> ❗️ Important
>
> A value-added service can only be used if it is enabled in the carrier configuration (green checkmark). Otherwise it is ignored and the response contains a warning.

![](https://files.readme.io/147488f-image.png)

# Info Texts: carrierInfoTexts

<Callout icon="💡" theme="default">
  ### German: Hinweistexte
</Callout>

Info texts are used by carriers that need or can process additional data of a specific text type. The *identCode* of an info text specifies which predefined message will be sent to the carrier. The available info texts vary for each carrier.

```json
"shipment": {
    "...":"...",
    "carrierInfoTexts": [
      {
        "identCode": "00",
        "parameter": "some info for the carrier" //only necessary if Additional info = Required.
      }
    ]
}
```
```xml
<shipment>
  <...></...>
  <carrierInfoTexts>
    <identCode>00</identCode>
    <parameter>some info for the carrier</parameter> //only necessary if Additional info = Required.
  </carrierInfoTexts>
</shipment>
```

In Carrier Connect go to **Master data > Carrier configurations**. Open the relevant carrier and choose the tab **Info texts**. You can find the right *identCode* in the column **Name**:

> ❗️ Important
>
> Use only the part before the hyphen.
>
> **Example:**\
> For `00 - General comment:`, use `00` as the *identCode*.

If additional information is needed, enter it in the *parameter* field.

![](https://files.readme.io/22e642f64efe857c87d9730ee03276376f90e0892f4937b00ebb1fe41f0b10af-image.png)

# References and Texts: referencesTexts

<Callout icon="💡" theme="default">
  ### German: Referenztexte
</Callout>

![](https://files.readme.io/e0c9f61-image.png)

Reference texts can be used to transmit standardized types of information to Carrier Connect. These fields are often used as additional shipment data. However, **not every text will be transmitted to the carrier. This depends on the carrier and their systems.**

```json
"shipment": {
  "referencesTexts": [
    {
      "type": "PO_NUMBER",
      "value": "order123456789"
    }
  ],
  ...
}
```
```xml
<shipment>
  <referencesTexts>
      <type>PO_NUMBER</type>
      <value>order123456789</value>
  </referencesTexts>
  ...
</shipment>
```

To use these references and texts there are two fields to be filled:

* `type`: Name of the reference field. All valid types are listed in the <a href="https://transport-freight-management.docs.developers.aeb.com/reference/createshipment" target="_blank">API Reference</a> (createShipment > shipment > referencesTexts > type) of Carrier Connect.
* `value`: Value of the reference field.

# Additional Fields: additionalValues

<Callout icon="💡" theme="default">
  ### German: Zusatzfelder
</Callout>

![](https://files.readme.io/7d8bf47-image.png)

There are two use cases for additional fields:

1. A carrier can require specific information for each shipment that is not typically needed by other carriers.
2. The fields can be customer-specific and help with process control.

The additional fields available for a carrier are listed in Carrier Connect under **Master data > Carrier configurations**. Open the relevant carrier and choose the tab **Additional values**. The column **Business object** shows whether a field belongs to the shipment, a package, an item or a hazardous goods item; send it in the `additionalValues` of that object.

To use an additional field, there are three fields to be considered:

* `name`: The name of the additional field, as shown in the column **ID** of the carrier configuration.
* `type`: The type of format that is used for the value.
* `value`: The actual value of the field.

```json
"shipment": {
  "additionalValues": {
    "fields": [
      {
        "name": "ACCNO",
        "type": "string",
        "value": "123456"
      }
    ]
  }
}
```
```xml
<shipment>
  <additionalValues>
      <fields>
          <name>ACCNO</name>
          <type>string</type>
          <value>123456</value>
      </fields>
  </additionalValues>
  ...
</shipment>
```

Depending on the type of field there are different formats. All valid types are listed in the <a href="https://transport-freight-management.docs.developers.aeb.com/reference/createshipment" target="_blank">API Reference</a> of Carrier Connect.
