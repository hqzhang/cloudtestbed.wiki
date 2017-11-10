```
#!/usr/bin/python
# import module
from lxml import etree
# input xml file
tree = etree.parse("my.xml")
root = tree.getroot()

# for scan all nodes(donot care namespace)
for var in root:
    print root.index(var), var.tag,var.text
    for war in var:
       print root.index(war), war.tag,war.text

# xpath search node name (need care namespace)
node = tree.xpath('/Node/Item/Name') 
node = tree.xpath('/ns:Node/ns:Item/ns:Name',namespace=map )

# get and set

rtext = tree.xpath('/Node/Item/Name/text()')
# update node
r[0].text=value
# create information
 product = '''
            <ProductSection mfusion-required="false">
                <Info>CoreOS Virtual Appliance</Info>
            </ProductSection> 
            '''
# format info
product_entry = etree.fromstring(product)
# get position
subroot= root.getchildren()
# insert information
subroot[2].insert(2, product_entry)
# writeback
tree.write('output.xml')
```