This is technically part of the ARC Extended API. Notating here for now.

## Quickcast API Functions

### Find Book (AKA: Get Book)
Finds a Quickcast Book by name. Returns the first match found, if there's multiple.

#### Syntax
`ARC.XAPI.Quickcast.FindBook(name)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| name | string | The name of the book to find |

| Return | Type | Description |
| ------ | ---- | ----------- |
| QuickcastBook | Frame Object | The actual Quickcast Book Frame/Object. You can call it's internal functions directly from it. |

#### Example
`ARC.XAPI.Quickcast.FindBook("My Quickcast Book 1")`

***

### New Book (AKA: Create Book)
Creates a new Quickcast Book with the name provided, and optional the default style to use for it. New books always start with one blank page already added.

#### Syntax
`newBook, newPage = ARC.XAPI.Quickcast.NewBook(name, style)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| name | string | The name of the book to create |
| style | string | The name of the style to use. This uses internal names. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| QuickcastBook | Frame Object | The actual Quickcast Book Frame/Object. You can call it's internal functions directly from it. |
| QuickcastPage | Frame Object | The actual Quickcast Page Frame/Object. You can call it's internal functions directly from it. |

#### Example
`local newBook, newPage = ARC.XAPI.Quickcast.NewBook("Fire Spells", "RED")`

***

### Get Page from Book
Gets a page from a book, based on it's page number (index).

#### Syntax
`page = ARC.XAPI.Quickcast.GetPage(book, index)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| book | QuickcastBook (Object) or string | The actual QuickcastBook object, or the name of the book to find & use a book by name. |
| index | integer | The page number / index of the page to get. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| QuickcastPage | Frame Object | The actual Quickcast Page Frame/Object. You can call it's internal functions directly from it. |

#### Example
`local secondPage = ARC.XAPI.Quickcast.GetPage("Fire Spells", 2)`

***

### Add New Page to Book
Adds a new page to a Quickcast Book.

#### Syntax
`page, index = ARC.XAPI.Quickcast.NewPage(book, spells, profile)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| book | QuickcastBook (Object) or string | The actual QuickcastBook object, or the name of the book to find & use a book by name. |
| spells | array or nil | An array of commID's that should be in the page by default. Can be set as nil to skip if planning to use a profile name / dynamic page instead. |
| profile | string or nil / optional | The profile to use, if it should be a dynamic page. Leave blank if you want to use spells added manually (aka: static/normal page). Setting this will over-ride any spells added manually and just use the spells from the profile name. |

| Return | Type | Description |
| ------ | ---- | ----------- |
| QuickcastPage | Frame Object | The new Quickcast Page Frame/Object. You can call it's internal functions directly from it. |
| index | integer | The page number / index it was added at inside the book. |

#### Example
`local newPage, newPageIndex = ARC.XAPI.Quickcast.NewPage("Fire Spells", {"myCoolSpell1", "anotherCoolSpell2"})`
`local newPage, newPageIndex = ARC.XAPI.Quickcast.NewPage("Fire Spells", nil, "Fire Spells Profile")`

***

### Set Book Style
Set/Change a book's style.

#### Syntax
`ARC.XAPI.Quickcast.SetBookStyle(book, styleName)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| book | QuickcastBook (Object) or string | The actual QuickcastBook object, or the name of the book to find & use a book by name. |
| style name | string | The name of the style to use. Internal names only. |

#### Example
`ARC.XAPI.Quickcast.SetBookStyle("Fire Spells", "PRISMATIC")`

***

### Go to Page in Book
Changes a book's current shown page to another page number/index.

#### Syntax
`ARC.XAPI.Quickcast.GotoPage(book, pageNumber)`

#### Parameters

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| book | QuickcastBook (Object) or string | The actual QuickcastBook object, or the name of the book to find & use a book by name. |
| page number | integer | The page number / index to set as the book's currently selected page. |

#### Example
`ARC.XAPI.Quickcast.GotoPage("Fire Spells", 2)`

***

## QuickcastBook & QuickcastPage internal functions:

### QuickcastBook

| Function | Description | Input | Returns |
| -------- | ----------- | ----- | ------- |
| book:GetCurrentPageNumber() | Get's the currently selected page's index | none | page number (integer) |
| book:GetCurrentPage() | Get's the currently selected page's Frame Object | none | Quickcast Page (Frame Object) |
| book:GetPageByIndex(index) | Get's a page's object from index | index (integer)| Quickcast Page (Frame Object) |
| book:GoToPageNumber(number) | Change book's selected page | number (integer) | none |
| book:GoToPage(page) | Changes book's selected page, by page object | Quickcast Page (Frame Object) | none |
| book:GoToFirstPage() | Change the book's selected page to the first page | none | none |
| book:GoToLastPage() | Change the book's selected page to the last page | none | none |
| book:PreviousPage() | Change the book's selected page to the previous page | none | none |
| book:NextPage() | Change the book's selected page to the next page | none | none |
| book:GetNumPages() | Gets the number of pages in the book | none | number of pages (number) |
| book:GetStyle() | Get's the currently selected page's index | none | style index (number) |

### Quickcast Page

| Function | Description | Input | Returns |
| -------- | ----------- | ----- | ------- |
| page:GetNumSpells() | Gets a count of how many spells are saved to the page. | none | number of spells assigned on this page (integer) |
| page:GetSpells() | Gets an array of all spells currently saved to the page. | none | Array of Spell CommIDs |
| page:ReorderSpell(currentIndex, newIndex) | Changes where a spell is in the order or spells. | currentIndex (integer), newIndex (integer) | page number (integer) |
| page:AddSpell(commID) | Adds a spell by CommID to the page. | commID (string) | none |
| page:RemoveSpell(commID) | Removes a spell by CommID from the page. | commID (string) | none |
| page:GetProfile() | Get's the currently selected page's profile name | none | Profile Name (sring) |
| page:SetProfile(name) | Sets the page to have & use a Profile for a Dynamic Page - Set to nil to change it to a static page. | profileName (string) or nil | none |
    