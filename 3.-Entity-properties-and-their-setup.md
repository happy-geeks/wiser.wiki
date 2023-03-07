# Basic entity properties
In this part we will describe all the different options of an entity-property. The entity-properties are all saved in the table '`wiser_entityproperty`'. Within the user interface of Wiser (the front-end project) Wiser extensivly depends on the commercial framework Kendo UI from Telerik. So if you want to use Wiser you should buy a licence for this UI framework or alter Wiser to work with another or your own UI framework for the differend fieldtypes. Some fieldtypes are easy (like input-fields) but other offer extensive capabilities like tables or data-pickers. We added custom functionality for most of the on Kendo-UI based components offered in Wiser and this custom functionality is described in this article. But you can also use other (non-descibed) standard functionalit of the Kendo Components, for more information on Kendo UI see the [Kendo website](https://www.telerik.com/kendo-jquery-ui).

Below are the different settings of a entity-property in Wiser, these settings all correspondent with a column in the wiser_entityproperty table of Wiser:

### Basic settings
| Column | Default value | Uitleg
| ------- | ------- | ------- |
| entity_name |  | The name of the entity type to which this field belongs. |
| link_type | 0 | If this is a field belonging to a link between 2 items, you must enter the type number of that link here. Note: entity_name should then be left blank. | 
| inputtype | input | The type of field, see the fields section for all options and explanations of each field |
| display_name |  | The tite of the field as shown in Wiser. So this is what the user sees. |
| property_name |  | The name of the field as it should be stored in the database (in the wiser_item details table). If this value is empty, the display_name is used. | 
| default_value |  | The default value of the field as filled for new items the first time they are saved (note: not upon creation of a new item!). With input type "Empty" HTML can be placed here, which should be shown in the "empty" block. |
| language_code |  | If there are multiple languages in which a property of an entity must be stored, the language code can be entered here.  The property_name for each language is then the same, but the language_code should be filled differently for each language. This is ultimately also stored in the table wiser_itemdetail, where there is a UNIQUE INDEX on item_id, key, andlanguage_code, making this possible. |
| ordering |  | Determines the location of this field among all others; this is the default order in which the fields are displayed. This order also determines the order of the tabs; the fields are loaded in the specified order and the first time a new 'tab_name' occurs, it is created. |

### Properties that determine how data in this field is saved
| Column | Default value | Uitleg
| ------- | ------- | ------- |
| enable_aggregation | 0 | Set to 1 to ensure that the value of this field is also stored in an aggregation table. When an entity has this enabled for 1 or more fields, Wiser - when an item of this type is created or modified - automatically creates an aggregation table for that entity type, if it does not already exist. By default, this table is called `aggregate_[entity type]`. For more information, see Handling Wiser items (TODO). These aggregation tables have as purpose that information can be read fast without having to join all different separate values from the original key/value based wiser_itemdetail table. |
| aggregate_options |  | In JSON format, this is where additional options for aggregation of this field are defined. For more information, see Handling Wiser items (TODO) |
| also_save_seo_value | 0 | Set this value to 1 if you also need the search engine friendly variant for the value of the field in question (i.e. the lower-case value without punctuation). When this is set, an extra line is added to wiser_item detail or wiser_itemlinkdetail with the original property_name + _SEO as key. The value then contains the value you can use directly in a URL, for example. |

### Properties that determine the Lay-out
| Column | Default value | Uitleg
| ------- | ------- | ------- |
| width | 0 | The width of the field in percentage of the available window. So 100 = full width. |
| height | 0 | De hoogte van het veld in pixels. |
| tab_name |  | The name of the tab in which this field should be shown. Leave blank to show the field in the default "Gegevens" tab. |
| group_name |  | This column is used for grouping fields. |
| explanation |  | The explanation for a field, to explain to the user what they should fill there. This explanation is displayed below each field by default, if filled, but can also be displayed as a popout, which is configurable via the property 'extended_explanation'. |
| extended_explanation | 0 | Set this value to 1 when this field needs a longer explanation (generally we mean more than 1 sentence). The explanation is then no longer shown below the field, but this field will get an info-icon and if the user clicks on it, this information will be shown on the right side of the screen. |
| label_style | normal | The way the label is displayed. Has one of these possible values: <ol><li> normal: The label is shown above the field</li><li> inline: The label is displayed to the left of the field.</li><li> float: The label is shown inside the field when it is empty and not focussed and above it when it has a value or the focus.</li></ol> |
| label_width |  | The width of the label. Used only when `label_style` is set to `inline`. |
| css |  | Allows you to add custom CSS to the field. |

### Functionality properties
| Column | Default value | Uitleg
| ------- | ------- | ------- |
| mandatory | 0 | Enter 1 here if the field is required to be filled. The user will then get an error message on save if they did not fill the field. |
| readonly | 0 | Enter 1 here if the value of the field should not be modified by the user. |
| regex_validation |  | Here you can enter a regular expression ([see regex101](https://regex101.com/)) that should validate the entered value of the field. If the entered value does not pass this, the user gets an error message when saving. |
| save_on_change | 0 | If set to 1, an item is saved immediately after adjusting the value of this field. |
| access_key |  | The keyboard shortcut that allows the user to bring the focus to this field. |
| visible_in_overview | 0 | Set this value to 1 if this field should also be included by default in summary tables of this entity. |
| overview_width | 100 | The width (in pixels) of the column in a summary table, if this field is shown in such a grid (via visible_in_overview). |

### Advanced and/or specific properties
| Column | Default value | Uitleg
| ------- | ------- | ------- |
| options |  | Here a JSON object can be filled with specific settings for this field. See the Fields section for more information and examples. Note that this must be valid JSON; for example, all properties must have double quotes around the name, example: { "mode": 3 }. |
| data_query |  | Some field types (such as a combobox and a grid) load data. This can also be data from the result of a specific SQL query. This query can be filled here. <br><br>It is recommended not to use this anymore, possibly this column will be removed in the future. The best approach is to fill the query in the table wiser_query and then enter the ID in the settings of this field. <br><br>See the explanation of the respective fields types for more information. |
| action_query |  | This is used for field type action-button, here a query can be entered that should then be executed when that button is clicked. <br><br>It is recommended not to use this anymore, possibly this column will be removed in the future. The best approach is to fill the query in the table wiser_query and then enter the ID in the settings of this field. <br><br>See the explanation of the respective fields types for more information. |
| search_query |  |  |
| search_count_query |  |  |
| grid_delete_query |  |  |
| grid_insert_query |  |  |
| grid_duplicate_query |  |  |
| grid_update_query |  |  |
| custom_script |  | Hier kan  custom JavaScript voor het veld gevuld worden. Zie het hoofdstuk Custom scripts TODO voor meer informatie. |
| visibility_path_regex |  | A regular expression executed on the full path of the item as it appears in Wiser's tree, provided the item is opened in a hierarchical module. If the path matches the regular expression, the field is shown, otherwise it is hidden. <br><br>Used only for items opened via Wiser's tree. If an item is opened in any other way, the field will always be visible regardless of what is entered here (provided the user has the appropriate permissions to see the field). |
| module_id | 0 | The ID of the module. |
| automation |  |  |

### Dependency's on other fields
| Column | Default value | Uitleg
| ------- | ------- | ------- |
| depends_on_field |  |  |
| depends_on_operator |  |  |
| depends_on_value |  |  |
| depends_on_action |  |  |

# Field types
There are a lot of different type of field available in Wiser, each for different purposes. Here is the list of fieldtypes and the options they all have. Some of them have even more options that are not described here because they are based on KendoUI components. See the documentation of KendoUI for all the options.

## Input
This is a default 1-line text field. 

### URL option

It is possible to set this input-box to contain a url. This can be done by setting the value `type` to `url` in the `options` field. An extra button will appear next to the text field which can be clicked to open the entered link. It is also possible to add a `prefix` and `suffix`. The prefix is something that is added at the front of the URL before opening and suffix is added at the back of the URL upon opening. Example:

```
{
   "type": "url",
   "prefix": "http://www.yourwebsite.com/",
   "suffix": "?openedfromwiser=1",
   "skipOpenUrlDialog": false
}
```

By default, when the user opens this URL, a question is asked whether they want to open the link within Wiser (in an iframe in a Kendo Window), or in a new window (new tab in browser). This question can be disabled by setting the `skipOpenUrlDialog` option to `true`.  It is recommended to set this option to true if there are links to internal websites in the field in question, because many websites are protected against loading within an iframe from another domain.

### Save on pressing Enter

Furthermore, it is also possible to set that the corresponding item is saved as soon as the user presses enter in the this field. To do so, set the `saveOnEnter` option to `true`.

## Secure input

This type of field can be used for values that need to be stored securely. For example, you can use this for storing passwords. Here you can choose whether the value should be stored as hash or encrypted.

You can set the following things in options:
| Property | Mandatory | Default value | Explanation
| ------- | ------- | ------- | ------- |
type | No | text | Allows you to change the type of the HTML input element. For password fields you can enter password here, for example.
securityMethod | No | GCL_SHA512 | Use this option to define how the value should be stored. The following options are available: <br><br>GCL_SHA512: Store the value as a hash with salt. This then uses the StringExtensions.ToSha512ForPasswords() functionality in the GCL. This automatically adds a random salt to the same hash, eliminating the need for an extra column in the database. <br><br>GCL_AES: To encrypt the value with AES. This uses the StringExtensions.EncryptWithAesWithSalt() function of the GCL. If you use this, you can also provide a passphrase / encryption key in the SecurityKey property.<br><br>AES: To encrypt the value with AES. This option works much the same as GCL_AES, except that with this function the result is always the same because no random salt is used. This uses the StringExtensions.EncryptWithAes() function from the GCL.
 | securityKey | No |  | This option is used only for encryption methods, not for hashes. It is empty by default. The functions "GCL_AES" and "AES" use a default key (which is configurable by application) which is used when you leave this value empty here. |

## Textbox

This is a standard text field that can contain multiple lines. You can specify the type of text here. If you set nothing, it will be a default text field, if you set something, [CodeMirror](https://codemirror.net/) will be used. You can set this in the property `type` and you can set one of the following options:

* css
* javascript
* mysql
* xml
* html
* json

Example option field:
```
{
   "type": "mysql"
}
```

## Datetime picker

This type of field can be used to select a date and/or time. You can set whether it should be a date + time field (this is the default), a time-only field or a date-only field.  You can do this by filling in a JSON object in the `options` with the property `type`. You can then enter `date` or `time` as the value there. 

If you want to set that the default value of the field should always be the current date and/or time, you can do so by adding this to options: `"value": "NOW()"`.

The date is always stored within Wiser in the format YYYY-MM-DD and the time in the format HH:MM:SS.

Example settings for a date time picker:
```
{ "type": "date", "value": "NOW()" }
```

You can also enter a minimum date and/or time. For example for a time picker you can do this:
```
{ "type": "time", "min": "14:00" }
```

## Combobox (single select)

This is a dropdown into which the user can also type (and thus search or filter). A combobox can be set up in different ways. 

There are 2 properties of the combobox that can always be set, namely:

`useDropDownList`. When this property is set to `true`, a `kendoDropDownList` is used and otherwise a `kendoComboBox` is used. In the latter, a value can be entered to search the list of options **or** to enter a new value **or** to leave it empty. As a consequence, the list can only be opened by clicking the arrow. With a `kendoDropDownList`, the entire field can be clicked to open the list of choices and then a separate search field is displayed to filter within the choices. Only one can be selected from the available options.

The second option that is always available is optionLabel. This allows you to replace the default placeholder with another text. For more information, see Kendo's [documentation](https://docs.telerik.com/kendo-ui/api/javascript/ui/dropdownlist/configuration/optionlabel#optionlabel).

The other settings of this component depend on how the list of choices should be constructed. There are several options here (such as filling from a query or a fixed predefined list and more).

(**Note:** _If you expand these options, also check if you need to change anything in the import module, which also uses these settings, for importing values from ComboBoxes_).

### Fill from a query
Getting your data from your own table; You can do this by entering your own query in the column `data_query`. The only requirement for this query is that it must contain two columns: `id` and `name`. The `id` column should contain the value to be stored in the database and the `name` should contain the value the user sees in Wiser. The id and name may contain the same value.
Examples:
```
SELECT id, name FROM easy_items ORDER BY name DESC;
```
You can use the ID of the opened item in this query, by using the variable `{itemId}` in the query.
```
SELECT id, name FROM available_colors WHERE productId={itemId};
```
It is possible to use additional data from this query to populate other fields of the item (on which this combo box is located) when someone selects a value in the combo box. To accomplish this, you must retrieve additional information in the query and use the property `linkedFields` in the `options`. That property should then contain an array of all fields linked in this way. The query must then contain columns with exactly the same names and the item must then, of course, also contain fields with those names.
With the property `overwriteExistingValues` you can indicate whether the values of the query of the dropdown should be taken over even if the fields on the item are already filled. This defaults to `false`, which means that only fields with no value are automatically filled.

An example query and JSON of this is then this:
```
SELECT 
	i.id,
	i.title AS name,
	id1.`value` AS Address,
	id2.`value` AS Zipcode,
	'US' AS Country
FROM wiser_item i
LEFT JOIN wiser_itemdetail id1 ON id1.item_id = i.id AND id1.key = 'Address'
LEFT JOIN wiser_itemdetail id2 ON id2.item_id = i.id AND id2.key = 'zipcode'
WHERE i.entity_type = 'customer'
AND i.removed = 0
ORDER BY i.title ASC
```
```
{
	"linkedFields": ["Address", "Zipcode", "Country"],
	"overwriteExistingValues": true
}
```
Furthermore, you can also use the ID of the opened item in the query, by using the variable `{itemId}` in the query.

### Fill with all items of a type
The 2nd option to populate the data in the combo box is to display a list of all items of a particular entity type. You can do this by populating a JSON object in the options column with the following properties:

| Property | Mandatory | Explanation |
| ------- | ------- | ------- |
| entityType | yes | The name of the entity type whose items you want to show all. |
| searchInTitle | no | This defaults to true, set to false to indicate that item titles should not be searched when someone types a value in the dropdown. |
| searchEverywhere | no | This defaults to false. This means that only items are shown that are linked (via `wiser_itemlink`) to the opened item. Set to true if you want to show all items of that entity type. |
| searchFields | no | Allows you to specify an array of strings. These are the names of the fields to be searched in when someone searches the combo box. |
| minLength | no | This is the minimum number of characters someone must enter before searching for results. By default, this is set to 0, which means that the search is done immediately without entering anything, giving the user all the options right away. If you enter a value higher than 0 here, then a search is not performed until someone enters something. So this also means that there are initially no choices in the combo box. |

Example:
```
{
	"entityType": "customer",
	"searchInTitle": false,
	"searchFields": ["firstname", "lastname"],
	"searchEverywhere": true
}
```

### Fill with fixed values
The third option is to populate the list with fixed values by overwriting the dropdown's dataSource in the options column. Example:
```
{
    "dataSource": [
        { "name": "Male", "id": "1" }
        { "name": "Female", "id": "2" }
        { "name": "X", "id": "3" }
    ]
}
```

### Fill with users
You can also show a list of all users who can log in to Wiser, for the given client. You can show all users (by leaving out or empty userTypes) or only users of one or more types (by entering an array of values in userTypes). You can also select the logged-in user automatically, by filling the property value with "{userId}".  Example:
```
{
    "dataSource": "wiserUsers",
    "value":"{userId}"
    "userTypes": [ "administrators"]
}
```

### Fill from dataselector
You can set the property "dataSelectorId". In it, you then enter an ID of a Data Selector from wiser_data_selector. That data selector is then executed and the combobox is filled with the result. With dataTextField you can set which property contains the text value to be shown in the combobox. Example:
```
{ 
    "dataSelectorId": 7, 
    "dataTextField": "lastname" 
}
```

### How to store the selected value

For comboboxes and multiselects, you can set that the selected values should be stored as a link in the `wiser_itemlink` table instead of a value in the `wiser_item` detail table (which is default). To do this, you need the settings below, which work for all of the above options, as long as from them comes an ID that exists in the wiser_item table.

| Property | Explanation |
| ------- | ------- |
| saveValueAsItemLink | Set this option to true to enable this functionality. |
| linkTypeNumber | This is the type number used in `wiser_itemlink`. |
| currentItemIsDestinationId | By default, the opened item is linked to the value(s) chosen in the combo box. If this value is set to true, the entered values are linked to the opened item. |

**Note!** Always make sure that you define unique values for linkTypeNumber that are not already used by other fields!

### Creating new items via combobox

It is also possible to set up that users can create new items at a combobox field. If this is set, an extra button will be visible to the right of the combobox, which will open a screen to create a new item. After saving, the combobox will automatically refresh and the new item can be selected immediately.

To set this up, the subobject newItems must be added to the options. That object will then have the following properties:

| Property | Mandatory | Explanation |
| ------- | ------- | ------- |
| allow | no | Set this value to true to enable this functionality. Default is false. |
| entityType | yes | The entity type for new items created via this option. If not filled, the entityType of the combo box is used, if it is filled. One of the 2 must always be filled, otherwise the button will not be visible. |
| parentId | no | Enter here the ID of any folder/item to which the new item should be linked. Default is 0. |
| linkTypeNumber | no | The type number of the link between the new item and parentId. Default is 1. |
| moduleId | no | The ID of the module for which the item should be created. This is not required, but if a correct number is not filled here, the item may not be visible anywhere. For master data module items, enter 700. Default is 0. |

Example:
```
{ 
	"entityType": "branche",
	"searchEverywhere": true,
	"newItems": {
		"allow": true,
		"parentId": 14,
		"linkTypeNumber": 1,
		"entityType": "branche",
		"moduleId": 700
	}
}
```

### Add button for opening the selected item

To allow users to open the selected item directly (in a new window), the `allowOpeningOfSelectedItem` option can be set to `true`. In addition, the query that retrieves the data must also contain the columns `encrypted_id` and `entity_type`.

This button becomes visible only if a value is also selected in the dropdown.

## Multiselect

This type of field basically works exactly the same as the Combobox, with the difference that here the user can make more than 1 choice.

### Checkbox group

A multiselect can also be used in another form, namely as a group of checkboxes. For this, there is an option called `mode` (which you can set in the `options` column) that you can give the value `checkBoxGroup`. 

<TODO: image here>

The image in the top (header) bar can be set using the options `mainImageId` or `mainImageUrl`. With `mainImageId` an ID from `wiser_itemfile` can be entered and with `mainImageUrl` a fixed (external) image can be entered.

The different options shown can come from different sources. This works the same as for a single-select combobox field, see that documentation of the Combobox for more information.

For the multiselect there an extension, namely to indicate which image should be shown for each checkbox. This can be done in several ways:

1. It may be a URL. The dataSource must then contain a property `imageUrl` containing the URL to the image. This must be a full URL.

2. It may be a specific image from `wiser_itemfile`. The dataSource must then contain a property `imageId` containing the ID from `wiser_itemfile`.

3. It may be an image associated with an item. The dataSource must then contain a property `id` (which was required anyway for the component) containing the ID from `wiser_item`. Then there must also exist a property `imagePropertyName` containing the value from the `property_name` column of the `wiser_itemfile` table of the desired image. This property can be set in the dataSource per item, or globally in the `options`-value of the field.

Example settings:
```
{
	"entityType": "paymentmethod",
	"searchEverywhere": true,
	"mode": "checkBoxGroup",
	"mainImageUrl": "https://yourwebsite.com/image.png"
	"imagePropertyName": "icon"
}
```

## Iframe

This component allows an iframe with a dynamic URL to be placed on an item. A query can be entered in the `data_query` column and a URL in the `default_value` column. The URL can then contain variables that are then replaced with the results of the query. Any column that is returned from the query can be used in it. If the query returns multiple records, only the first record is used and the rest are ignored.

Note that the website you are trying to load into the iframe here must allow external loading and must also be accessible via SSL (httpS).

Example query:
```
SELECT 123 AS test1, 'abc' AS test2
```
Sample URL:
```
https://www.yourdomain.com/test/?value={test1}&anothervalue={test2}
```
The final URL loaded into the Iframe is then:
```
https://www.yourdomain.com/test/?value=123&anothervalue=abc
```

## Checkbox (or switch)

This type of field involves a yes/no or on/off value. If you don't set anything, it just becomes a "normal" checkbox. 

The field can also be set as a switch with an image. To set this you need to set the `mode` option to `switch` and you can add an `imageId` to load an image from the `wiser_itemfile` table, or an `imageUrl` to load an external image.

Examples:
```
{
	"mode": "switch",
	"imageId": 115
}
```

```
{
	"mode": "switch",
	"imageUrl": "https://yoururl.com/image.png"
}
```

## Color-picker

This field results in the "default" color picker from Kendo. We have not added any additional functionality to this except of course that the data is saved and loaded from the Wiser database. You can read [here](https://docs.telerik.com/kendo-ui/api/javascript/ui/colorpicker?_ga=2.100572318.1618096245.1569232989-491386288.1525267708#configuration) what you can additionally set up and [here](https://demos.telerik.com/kendo-ui/colorpicker/index) are some demos.

## File upload

This is a component that allows adding files to the wiser_itemfile table. This is a Telerik Kendo UI component, you can view its documentation [here](https://docs.telerik.com/kendo-ui/api/javascript/ui/upload?_ga=2.59087021.1618096245.1569232989-491386288.1525267708#configuration). 

By default, users can upload multiple files. If you want them to be able to upload only 1 file (per field), set the `multiple` option to `false`.

By default it is only possible to upload files, but there is also a setting to indicate that users can add a URL to a file. To use that, enter the  `"showAddFileUrlButton": true` option.

Files are stored in the database by default. It is also possible to store them physically on server(s) by uploading them via FTP.  The FTP data can be set via the master data module, create a folder there and add an entry of type `ftp_configuration` in that folder for each client server. If the particular Wiser setup does not already have this type, add it to `wiser_entity `and `wiser_entityproperty`. Then for each field, where files should not be added to the database, add the option `"useFtp" : true`. You can also set a subfolder where the images should be placed, using this option: `"uploadDirectory" : "folder/subfolder"`.

You can also add validation if you want users to be able to upload only files with certain extensions by setting the validation property as in the full example below:

```
{
    "validation" : {
        "allowedExtensions": [".jpg", ".jpeg", ".png", ".bmp", ".gif"]
    },
    "showAddFileUrlButton" : true,
    "multiple" : false,
    "useFtp" : true,
    "uploadDirectory" : "folder/subfolder"
}
```

**Readonly option**

It is also possible with this component to retrieve files by query and display them. For example to display a list of documents linked to the opened item. To do this, fill in the property `queryId` with a query from the table `wiser_query`. If this option is used, it is no longer possible to upload files. This query should contain the same columns as in the example below:

```
SELECT 
	id AS fileId,
	item_id AS itemId,
	file_name AS name,
	title,
	added_on,
	IFNULL(OCTET_LENGTH(content), 0) AS size,
	extension
FROM `wiser_itemfile`
WHERE item_id = {itemId}
```

## Empty (placing fixed HTML)

This type of field is intended to add "empty" blocks to the screen, for example, so that blocks can be better aligned or space can be made between two fields. Useful for padding a line, for example.

By setting the `default_value`, fixed HTML can be shown in the empty block. So you can also show static information in such a field. Or use custom scripting to make this information dynamic.

## Dataselector

This type of field displays a button that opens the Wiser 'data selector module' in a popup via an iframe. If an ID of a data selector is already stored in this field, that data selector is opened and otherwise a new, empty, data selector is displayed. When saving the data selector, its ID is stored in a hidden field located above the button. When the user saves the item itself, that ID is also stored in `wiser_itemdetail`.

The default text of the button is "Bewerken", but the text can be modified in this way:
```
{ "text": "Open data selector" }
```

## QR
This allows a QR code to be generated and displayed directly. A query must then be entered in the data_query column with the value of the QR code. This can be a URL or plain text.

Furthermore, the following options are available
| Column | Mandatory | Explanation |
| ------- | ------- | ------- |
| size | No | The size in pixels of the image. The image is always square, so this value is used for height and width. Default value is 250. |

## Chart

With the 'chart' field type, it is possible within Wiser to display charts in various forms supported by the [Kendo UI Charts functionality](https://demos.telerik.com/kendo-ui/bar-charts/index). Complementing this, of course, is the ability to have these charts populated with data from database managed by Wiser.

The most important property to be entered in the options field is queryId, which is the query from the table `wiser_query` used to retrieve the data.

In addition, all properties from the Kendo Charts documentation can be used to display this data. 

Example of a funnel representation:
```
{
	"queryId": 1,
	"title": {"text": "Leads funnel"},
	"legend": {"visible": false},
	"series": [{
		"type": "funnel",
		"labels": {
		          "visible": true, "background": "transparent", 
				  "template": "#= category #: #= value#"
				  },
		"colorField":"color",
		"dynamicSlope": false,
		"dynamicHeight": true,
		"field": "numberofleads",
		"categoryField": "fase"
		}],
	"dataSource": {
		"sort": {"field": "fase","dir": "asc"}				
	}
}
```

Example of a pie-chart representation:
```
{
	"queryId": 1,
	"series": [{
		      "type": "pie",
              "field": "amount",
              "categoryField": "name"
              }],
	"tooltip": {
               "visible": true,
               "format": "c",
               "template": "#= category # - #= kendo.toString(value, 'n0') #"
               },
	"dataSource": {
                  "sort": {"field": "name", "dir": "asc"},
                  "schema": {
                            "model": {
                                     "fields": {
                                               "name": {"type": "string"},
                                               "amount": {"type": "number"}
                                               }
                                     }
                             }
	                }
 }
```

Example of a bar-chart representation:
```
{	
	"queryId": 79,
	"title": {"text": "Number of leads per month"},
	"legend": {"visible": false},
	"seriesDefaults": {
                       "type": "column",
                       "labels": {"visible": false, 
                                  "background": "transparent", 
                                  "template": "#= dataItem.employeename #: #= value#"}
                       },
	"tooltip": {
               "visible": true,
               "template": "#= dataItem.employeename #: #= value#"
               },
	"series": [{
               "field": "numberofleads",
               "categoryField": "month",
               "stack":"lead", 
               "colorField":"leadscolor",
               "name": "#= group.value #"
                },
                {
               "field": "numberofprospects",
               "categoryField": "month",
               "stack":"prospect",
               "colorField":"prospectscolor",
               "name": "#= group.value #"
                },
                {
               "field": "numberdealsclosed",
               "categoryField": "month",
               "stack":"closed",
               "colorField":"closedcolor",
               "name": "#= group.value #"
               }],
	"dataSource": {"group": {"field": "employeename"}}
}
```

# Custom scripting for a field
For each field, you can execute custom JavaScript that applies only to that specific field. For example, this can be used to adjust the value of field Y based on a change in field X (such as automatically filling in street name after entering zip code and house number).

These custom scripts can be filled in the table wiser_entityproperty in the column custom_script. The script you then enter here is always placed below the default script for that type of field. In the case of fields where data is loaded asynchronously (such as grids and comboboxes), the custom script is executed only **after** that data is loaded, so you then also have access to a fully populated field.

In your script, you have access to a number of standard variables. The first variable is `field`, which is the HTML element of the field in question and is available in all cases. The second variable is `kendoComponent`, this is available only for fields that use kendo. These are almost all fields except input, textbox, checkbox and radiobutton. This variable contains the instance of the corresponding Kendo component and so you can use all functions and properties of that Kendo component (which can be found in the Kendo documentation). The last variable you can use is `options`, it contains all the settings you have filled in wiser_entityproperty in the options column and any default settings for that field type.  This variable is available for all fields that use Kendo.
