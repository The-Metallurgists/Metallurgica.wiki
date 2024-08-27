# Why Are They Here?
Chemical Compositions will display as a tooltip on supported items.

Their main purpose is to show the player what elements are in an item they have found and to give them an idea of what you can get through refining it.


# Adding Chemical Compositions to Your Items
Metallurgica features a data driven system for providing Chemical Compositions for items.
This was made with modpack devs in mind.

## How Do I Add My Own?
To add a composition to an Item you must create a file in: `data/{modid}/metallurgica_utilities/compositions/{filename}.json`

Within this file, it takes an `item` field as the identifier of the item to apply the composition to, and an `elements` field to specify the contained elements.

## Element Syntax
An element contains four fields.
- `amount` (integer)
- `areNumbersUp` (boolean)
- `bracketed` (boolean)
- `element` (string)

`amount` should be the amount of the specified element that is present.

`areNumbersUp` specifies whether or not the small numbers in the tooltip should be at the top (up) or bottom of the line.

`bracketed` specifies whether or not the element symbol should be contained within brackets. If more than one element in a row are bracketed then the brackets will merge.

`element` specifies the element to display as a lowercase value of its full name. The symbols are stored in the language file.

Here is the composition file for sphalerite, for example:
```json
{
  "elements": [
    {
      "amount": 1,
      "areNumbersUp": false,
      "bracketed": true,
      "element": "zinc"
    },
    {
      "amount": 1,
      "areNumbersUp": false,
      "bracketed": true,
      "element": "iron"
    },
    {
      "amount": 1,
      "areNumbersUp": false,
      "bracketed": false,
      "element": "sulfur"
    }
  ],
  "item": "metallurgica:sphalerite"
}
```
And the output is displayed as: "(ZnFe)S"