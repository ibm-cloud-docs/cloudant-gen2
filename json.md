---

copyright:
  years: 2015, 2026
lastupdated: "2026-12-01"

keywords: numbers, strings, booleans, arrays, objects, JSON parser, JavaScript

subcollection: cloudant-gen2

---

{{site.data.keyword.attribute-definition-list}}

# How JSON works with {{site.data.keyword.cloudant_short_notm}}: data types and syntax
{: #how-json-works}

Learn how {{site.data.keyword.cloudant_short_notm}} uses JSON for requests and responses, including numbers, strings, booleans, arrays, and objects, so that you format data correctly.
{: shortdesc}

Most requests and responses to and from {{site.data.keyword.cloudantfull}}
use [JSON](https://en.wikipedia.org/wiki/JSON){: external} for formatting the content and structure of the data and responses.

In {{site.data.keyword.cloudant_short_notm}} databases,
the JSON object is used to represent various structures,
including all documents in a database.

Parsing JSON into a JavaScript object is supported through the `JSON.parse()` function in JavaScript, or through various [libraries](/docs/cloudant-gen2?topic=cloudant-gen2-client-libraries#client-libraries) that perform the parsing of the content into a JavaScript object for you. Libraries for parsing and generating JSON are available for many major programming languages.

JSON is used because it's the simplest and easiest solution for working with data that uses a web browser. As a result, JSON structures can be evaluated and used as JavaScript objects within the web browser environment. JSON also integrates with the server-side JavaScript used within {{site.data.keyword.cloudant_short_notm}}. JSON documents are always UTF-8 encoded.

Be careful to follow these guidelines:

-   Your JSON structures are valid.
-   You normalize strings in JSON documents retrieved from {{site.data.keyword.cloudant_short_notm}}.

JSON supports the same basic types that are supported by JavaScript: numbers, strings, Booleans, arrays, and objects. 

## Numbers
{: #numbers}

Numbers can be integer or floating point values.

### Example of a number in JSON format
{: #example-number-json-format}

```json
123
```
{: codeblock}

## Strings
{: #strings}

Strings must be enclosed by double quotation marks. Strings support Unicode characters and escaping a backslash.

### Example of a string in JSON format
{: #example-string-json-format}

```json
"A String"
```
{: codeblock}

## Booleans
{: #booleans}

A `true` or `false` value.

### Example of a boolean in JSON format
{: #example-boolean-json-format}

```json
{
  "value": true
}
```
{: codeblock}

## Arrays
{: #arrays}

A list of values enclosed in brackets. The values that are enclosed can be any valid JSON.

### Example of an array in JSON format
{: #example-array-json-format}

```json
[
    "one",
    2,
    "three",
    [],
    true,
    {
        "foo":
        "bar"
    }
]
```
{: codeblock}

### Example of an array in JSON format (linear)
{: #example-array-json-format-linear}

```json
[ "one", 2, "three", [], true, { "foo": "bar" } ]
```
{: codeblock}

## Objects
{: #objects}

A set of `key-value` pairs,
such as an associative array,
or a hash.
The key must be a string,
but the value can be any of the supported JSON values.

### Example of a JSON object
{: #example-json-object}

```json
{
    "servings" : 4,
    "subtitle" : "Easy to make in advance, and then cook when ready",
    "cooktime" : 60,
    "title" : "Chicken Coriander"
}
```
{: codeblock}
