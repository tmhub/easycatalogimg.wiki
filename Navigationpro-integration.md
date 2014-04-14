### Add "Shop By" menu before first menu item
![Shop By menu with Root Category](https://i.cloudup.com/PIuGN9Imnr-3000x3000.png)

1. Navigate to NavigationPro backend interface and select menu to edit
2. Select first visible category
3. Open Siblings tab and press 'Add New Sibling' button
4. Fill the form with following values: 

 ```
Content:             <span class="nav-span">Shop By</span>
Dropdown Content:    {{widget type="easycatalogimg/list" enabled_for_anchor="1" enabled_for_default="1" category_id="category/3" category_count="100" subcategory_count="5" column_count="3" show_image="1" image_width="200" image_height="200" template="tm/easycatalogimg/list.phtml" category_to_hide="35" hide_when_filter_is_used="0"}}
Sort Order:          -100
Dropdown css styles: width: 600px;
padding:             10px 0;
 ```

![Shop By menu with Root Category backend](https://i.cloudup.com/RsmeQTn9n1-3000x3000.png)

### Replace standard NavigationPro dropdown with EasyCatalogImages widget
![Using EasyCatalogImages widget as category dropdown](https://i.cloudup.com/vqPNBjIY46-3000x3000.png)

1. Navigate to NavigationPro backend interface and select menu to edit
2. Open "Dropdown columns" tab and change Mode to "Custom"
3. Remove Subcategories column and add new column with following values:

 ```
Type:                Widget or Plain Html
Content:             {{widget type="easycatalogimg/list" enabled_for_anchor="1" enabled_for_default="1" category_id="category/15" category_count="100" subcategory_count="5" column_count="4" show_image="1" image_width="120" image_height="120" template="tm/easycatalogimg/list.phtml" hide_when_filter_is_used="0"}}
Width:               800
Show Detailed Configuration: Yes
Css Styles:          padding: 10px 0;
 ```

![Using EasyCatalogImages widget as category dropdown backend](https://i.cloudup.com/QQnTsLoiHC-3000x3000.png)