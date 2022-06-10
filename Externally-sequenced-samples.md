Description of the ordering procedure for analysis of samples sequenced outside Clinical Genomics. **Note!** The files must be transferred to Clinical Genomics delivery server Caesar.

The order is placed either directly through the Orderportal, see instructions [here](##Placing-the-order-directly-in-the-Order-portal) or through an orderform, see instructions [here](##Placing-the-order-through-an-orderform). 

## Placing the order directly in the Order portal

### Providing general information about the order
1. _Name_ the order. If you want to link the new order to an existing ticket in SupportSystem, name the order #[ticket id]
2. Select _Type_ of analysis from the dropdown list
   * **Balsamic analysis** (Sequencing/Existing data)
   * **Balsamic and UMI analysis** (Sequencing/Existing data)
   * **MIP analysis** (Sequencing/Existing data)
   * **MIP RNA analysis** (Sequencing/Existing data)

![](https://github.com/Clinical-Genomics/orderportal/blob/master/Wiki_seq_analysis_type_2.png)

3. Select _Delivery_ from the dropdown list

![](https://github.com/Clinical-Genomics/orderportal/blob/master/Wiki_seq_analysis_delivery.png)

4. Select _Customer_ from the dropdown list
5. Add an optional _Comment_ for the order
6. Press _Save_

### Providing information about the case/family
1. Press _Add family_ 
2. _Name_ the case/family. **Note!** The case/family name needs to be unique from previous orders
3. Select _Priority_ from the dropdown list (according to your contract or agreement)
4. For **MIP analysis**, select _Gene panels_ from the dropdown list. 
   * You can select one panel or several panels
   * If your gene panel is missing from the dropdown list, please contact us.

![](https://github.com/Clinical-Genomics/orderportal/blob/master/Wiki_seq_analysis_genepanels.png)

### Providing information about the sample
1. Press _Add sample_, next to the name of the case/family
2. Fill in the sample information

![](https://github.com/Clinical-Genomics/orderportal/blob/master/Wiki_seq_analysis_sample.png)

3. Special considerations for the different analysis _Types_:
   * **Balsamic analysis** and **Balsamic and UMI analysis**
      * _Elution buffer_ (choose from dropdown list)
      * _Bait set_ (choose from dropdown list). If your bait set is missing from the dropdown list, please contact us.
      * A case can only contain **one tumor** sample and **one germline** sample or only one tumor sample. If there are several tumors to be analyzed with one common germline sample, the order needs to be divided into two different orders, see more details [here].

![](https://github.com/Clinical-Genomics/orderportal/blob/master/Wiki_seq_analysis_balsamic.png)

   * **MIP analysis**
      * The sample names for _Mother_ and _Father_ can't be chosen for a child, until the parents have been added as individual samples to the family/case. As a mother only a female sample can be chosen and as father only a male sample can be chosen. 

![](https://github.com/Clinical-Genomics/orderportal/blob/master/scout_mom_dad2.png)

4. Add more _families/samples_ if needed
5. Press _Preview and submit the order_

## Placing the order through an orderform
1. Download the orderform [here](https://clinical-scilifelab.supportsystem.com/kb/faq.php?id=4).
2. Fill in the orderform according to instructions in the "information" tab in the orderform.
3. Submit your orderform in the Order portal using the _upload orderform_ field. 
4. Check in the Order portal that all information is correct i.e. there are no red markings for any of the samples. 
   * For single corrections the easiest way to correct it is directly in the Order portal. 
   * If there is a systematic error for several samples, edit the change in the orderform and upload it again.
4. Press _Preview and submit the order_.

## Placing an order for new samples to an existing case (directly in the Order portal)
This section is used for example to add parents (or another family member) to an already sequenced sample or to place an order for several tumors to be connected to the same germline sample.

If placing an order for several tumors to be analyzed with the same germline sample, start to place a regular order for one tumor + the germline sample, see instructions above. Then place an additional order for a new tumor sample using the germline sample as an already existing sample. Follow instructions below.

1. Start by fill in the general information for the order (see above for more instructions).
2. Press _Add family_ 
3. _Name_ the case/family with a new, unique name. **Note!** The name _cannot_ be identical to previous orders!
4. To add the previous samples to the new case:
   * Press _Add sample_ 
   * Start typing the Sample Name of a previous sample in the case. 
   * When the sample appears in a dropdown list called "**Existing samples**", select the correct sample. Now all fields should be marked grey for the sample. Press _Save_.

![](https://github.com/Clinical-Genomics/orderportal/blob/master/existing_sample2.png)

   * Perform the previous step for additional samples of the old case.
5. To add a new sample to the case:
   * Press _Add sample_ 
   * Fill in all sample information required
6. If the order is for **MIP analysis**, update the relations within the case e.g. mother, father

![](https://github.com/Clinical-Genomics/orderportal/blob/master/new_parents2.png)

7. Press _Preview and submit the order_.

## Placing the order for new samples to an existing case (through an orderform)
1. Add the new samples in the orderform, see more information above where to download and upload the form. 
   * Create a new, unique _Case ID_. **Note!** The ID _cannot_ be identical to previous orders!
   * If the order is for **MIP analysis**, do not add any relations (e.g. mother and father) in the orderform. It will be added in a later step.
4. Upload the orderform in the Order portal 
5. Edit the order in the Order portal, through finding the previous samples of the case:
   * Press _Add sample_
   * Start typing the _Sample Name_ of a previous sample in the case. 
   * When the sample appears in a dropdown list called "**Existing samples**", select the correct sample. Now all fileds should be marked grey for the sample. 

![](https://github.com/Clinical-Genomics/orderportal/blob/master/existing_sample2.png)

   * Press _Save_.
5. If the order is for **MIP analysis**, update the relations within the case e.g. mother, father.
6. Press _Preview and submit the order_.

------------

### Externally sequenced samples
Only analysis of samples sequenced outside Clinical Genomics. 
NOTE! The files must be transferred to CG

#### Filling out the web form


Press the add family button and fill in the information as prompted. 

![](https://github.com/Clinical-Genomics/orderportal/blob/master/fastq2.png)

Add sample/samples to this family.

![](https://github.com/Clinical-Genomics/orderportal/blob/master/external_sample.png)

Add more families/samples or **SUBMIT** the order.

