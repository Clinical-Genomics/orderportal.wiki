Order of library preparation, sequencing and analysis of human samples.

## Placing the order directly in the Order portal

1. Providing general information about the order
   1.1. _Name_ the order. If you want to link the new order to an existing ticket in SupportSystem, name the order #[ticket id]
   1.2. Select _Type_ of analysis from the dropdown list
       * **Balsamic analysis** (Sequencing/Existing data)
       * **Balsamic and UMI analysis** (Sequencing/Existing data)
       * **MIP analysis** (Sequencing/Existing data)
       * **MIP RNA analysis** (Sequencing/Existing data)

![](https://github.com/Clinical-Genomics/orderportal/blob/master/scout_order2.png)

   1.3. Select _Delivery_ from the dropdown list
   1.4. Select _Customer_ from the dropdown list
   1.5. Add an optional _Comment_ for the order
   1.6. Press _Save_

2. Providing information about the case/family
   2.1 Press _Add family_ 
   2.2 _Name_ the case/family. **Note!** The case/family name needs to be unique from previous orders
   2.3 Select _Priority_ from the dropdown list (according to your contract or agreement)
   2.3 For "MIP analysis", select _Gene panels_ from the dropdown list. You can select one panel or several panels. If your gene panel is missing from the dropdown list, please contact us.

![](https://github.com/Clinical-Genomics/orderportal/blob/master/scout_fam2.png)

Add sample/samples to your family

![](https://github.com/Clinical-Genomics/orderportal/blob/master/scout_sample2.png)


Please note that mother and father can't be chosen before these samples have been added to the family. As a mother only a female sample can be chosen and as father only a male sample can be chosen. 

![](https://github.com/Clinical-Genomics/orderportal/blob/master/scout_mom_dad2.png)


Add more families/samples or **SUBMIT** the order.

### Placing the order through an orderform
[Orderforms](https://clinical-scilifelab.supportsystem.com/kb/faq.php?cid=11). Download and use the file named _Order form_.

Submit your orderform using the _upload orderform_ field. Information on how to fill in the orderform can be found in the information tab in the orderform.

If information is missing in the orderform this must be filled in using the web form. Just correct the issued and save the sample/samples.

## Placing an order for new samples to an existing family (directly in the Order portal)
For example to add parents (or another family member) to an already sequenced sample. 
**Important!** The existing family-id must be used. Type in your family-id in the family name field and select the family from **Existing families** dropdown.

![](https://github.com/Clinical-Genomics/orderportal/blob/master/existing_fam2.png)

This adds the already existing sample to the order. Add the new samples to the family. Then **edit the mother/father fields for the index-patient** to create the pedigree-structure.

![](https://github.com/Clinical-Genomics/orderportal/blob/master/new_parents2.png)

### Placing the order through an orderform
If adding parents using an orderform, add the new samples in the orderform, **DO NOT** add any relation information in the orderform.
Upload the orderform in the orderportal.
Find the family in the order portal and select Add sample. Fill in the child name and select the sample from the **Existing samples** drop down menu. Edit the mother and father field and save the family.

![](https://github.com/Clinical-Genomics/orderportal/blob/master/existing_sample2.png)