### Block
* Xml code with all possible options
 ```xml
 <block type="easycatalogimg/list" name="subcategories" template="tm/easycatalogimg/list.phtml">
      <action method="setColumnCount"><count>4</count></action>
      <action method="setShowImage"><flag>1</flag></action>
      <action method="setImageHeight"><height>200</height></action>
      <action method="setImageWidth"><width>200</width></action>
      <action method="setCategoryCount"><count>4</count></action>
      <action method="setSubcategoryCount"><count>3</count></action>
      <action method="setResizeImage"><flag>1</flag></action>
      <action method="setUseImageAttribute"><flag>1</flag></action>
      <action method="setEnabledForAnchor"><flag>1</flag></action>
      <action method="setEnabledForDefault"><flag>1</flag></action>
      <action method="setHideWhenFilterIsUsed"><flag>0</flag></action>
      <action method="setCategoryId"><category>8</category></action>
      <action method="setCategoryToHide"><category>1,2,3</category></action>
      <action method="setCategoryToShow"><category>4,5,6</category></action>
 </block>
 ```

* Php code with all possible options
 ```php
 echo $this->getLayout()
      ->createBlock('easycatalogimg/list')
      ->setTemplate('tm/easycatalogimg/list.phtml')
      ->setEnabledForAnchor(true)
      ->setEnabledForDefault(true)
      ->setCategoryCount(4)
      ->setSubcategoryCount(3)
      ->setColumnCount(4)
      ->setShowImage(true)
      ->setImageWidth(200)
      ->setImageHeight(200)
      ->setHideWhenFilterIsUsed(false)
      ->setCategoryId(8)
      ->setCategoryToHide('1,2,3')
      ->setCategoryToShow('4,5,6')
      ->toHtml();
 ```

### Widget
![Widget interface](https://i.cloudup.com/Leg6OtcbwN-3000x3000.png)

Example of widget code:
```
{{widget type="easycatalogimg/list" enabled_for_anchor="1" enabled_for_default="1" category_count="100" subcategory_count="5" column_count="4" show_image="1" image_width="200" image_height="200" template="tm/easycatalogimg/list.phtml"}}
```

