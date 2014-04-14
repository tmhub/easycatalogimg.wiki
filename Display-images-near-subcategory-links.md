![Images near subcategory links](https://i.cloudup.com/KZcvUg47g_-3000x3000.png)

1. Open ```app/design/frontend/base/default/template/tm/easycatalogimg/list.phtml``` and find the following lines:
 ```php
                    <li>
                        <a href="<?php echo $_subcategory->getUrl() ?>"
                            title="<?php echo $this->htmlEscape($_subcategory->getName())?>"
                            class="category-name child-category"><?php
                            echo $this->htmlEscape($_subcategory->getName());
                        ?></a>
                    </li>
 ```

2. Replace them with:
 ```php
                    <li>
                        <a href="<?php echo $_subcategory->getUrl() ?>"
                            title="<?php echo $this->htmlEscape($_subcategory->getName())?>"
                            class="category-name child-category"
                            ><img src="<?php echo Mage::helper('easycatalogimg/image')->resize($this->getImage($_subcategory), 60, 60) ?>"
                                width="60"
                                height="60"
                                alt="<?php echo $this->htmlEscape($_subcategory->getName()) ?>"
                            /><?php
                            echo $this->htmlEscape($_subcategory->getName());
                        ?></a>
                    </li>
 ```

3. Save file and clear Magento cache at ```System > Cache Management```.

4. Add the css styles to your theme to make subcategory links look nice:

 ```css
 .easycatalogimg .list-subcategories li {
      background: none !important;
      padding: 0 !important;
      line-height: 60px !important;
 }
 .easycatalogimg .list-subcategories li a {
      text-decoration: none !important;
 }
 .easycatalogimg .list-subcategories li img {
      margin-right: 4px !important;
 }
 ```