Description of the ordering procedure for:
- New analysis of already analyzed samples
- New analysis of a case due to addition of new samples to the case
- New analysis of a case due to changes in the case structure
- New analysis of a case due to updated or new Gene list in MIP 

If placing an order for **several tumors to be analyzed with the same germline sample**, start to place a regular order for one tumor + the germline sample, see [Sequencing and analysis of human samples](https://github.com/Clinical-Genomics/orderportal/wiki/Sequencing-and-analysis-of-human-samples). Then place an additional order for a new tumor sample using the germline sample as an already existing sample. Follow instructions below.

Note that re-analysis is only possible of **samples from the same customer number**. If the re-analysis is for samples from another customer number the existing samples won't be visible in the Order portal to be selected. Those requests should instead go through [Support System](https://clinical-scilifelab.supportsystem.com/open.php) or as a request through [Scout](https://scout.scilifelab.se). The re-analysis is possible if the two customer numbers are part of the same **Customer group**. Contact Clinical Genomics through Support System to coordinate the creation of a Customer group.

**There are 2 ways of placing the order:**
* Directly through the Order portal, see instructions [here](#placing_order_order_portal) 
* Through an order form, see instructions [here](#placing_order_order_form)

<a name="placing_order_order_portal"></a>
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


If you want to order a rerun of an already existing case including all its original samples and case settings unchanged, follow the instructions in section [ordering a rerun of an already existing case](#ordering-a-rerun-of-an-already-existing-case).

In case you need to change the case name or delivery priority, create a new case including existing samples or order a re-analysis of individual samples please follow the instructions in section [ordering a new case including existing samples or a re-analysis of individual samples](#ordering-a-new-case-including-existing-samples-or-a-re-analysis-of-individual-samples).

### Ordering a rerun of an already existing case

1. Press _Add family_ 
2. To add an existing case to the order:
   * Type the name of the existing case 
   * When the case appears in a dropdown list under "**Existing families**", select the correct case. Now the samples from that case appear in the order with all fields marked grey.
3. Press _Save_.
4. For **MIP analysis**, you can edit the _Gene panels_ by selecting them from the dropdown list. 
   * You can select one panel or several panels
   * If your gene panel is missing from the dropdown list, please contact us.


### Ordering a new case including existing samples or a re-analysis of individual samples

#### Providing information about the case/family
1. Press _Add family_ 
2. _Name_ the case/family. **Note!** The case/family name needs to be unique from the previous order!
3. Select _Priority_ from the dropdown list (according to your contract or agreement)
4. For **MIP analysis**, select _Gene panels_ from the dropdown list. 
   * You can select one panel or several panels
   * If your gene panel is missing from the dropdown list, please contact us.

#### Adding samples to the case
1. Press _Add sample_, next to the name of the case/family
2. To add an existing sample to the case:
   * Start typing the Sample Name of the existing sample
   * When the sample appears in a dropdown list called "**Existing samples**", select the correct sample. Now all fields should be marked grey for the sample. Press _Save_.

![](https://github.com/Clinical-Genomics/orderportal/blob/master/existing_sample2.png)

3. Perform the previous step for additional existing samples.
4. If you wish to add a new sample to the case:
   * Press _Add sample_ 
   * Fill in all sample information required
5. If the order is for **MIP analysis**, update the relations within the case e.g. mother, father

![](https://github.com/Clinical-Genomics/orderportal/blob/master/new_parents2.png)

5. Add more _families_ if needed
6. Press _Preview and submit the order_

<a name="placing_order_order_form"></a>

## Placing the order for existing samples (through an order form)
1. Download the order form [here](https://clinical-scilifelab.supportsystem.com/kb/faq.php?id=4).
2. If you wish to add new samples for the analysis, add them to the order form.
   * Use new, unique _Case IDs_. **Note!** The ID _cannot_ be identical to previous orders!
   * If the order is for **MIP analysis**, do not add any relations (e.g. mother and father) in the orderform. It will be added in a later step.
3. If you wish to add already existing samples to the order, it's easiest done directly in the Order portal. 
4. Go to the Order portal and upload the order form by using the _upload order form_ button.
4. Edit the order in the Order portal, through finding the already existing samples to be added to the case:
   * Press _Add sample_
   * Start typing the _Sample Name_ of a previous sample in the case. 
   * When the sample appears in a dropdown list called "**Existing samples**", select the correct sample. Now all fileds should be marked grey for the sample. 

![](https://github.com/Clinical-Genomics/orderportal/blob/master/existing_sample2.png)

   * Press _Save_.
5. If the order is for **MIP analysis**, update the relations within the case e.g. mother, father.

![](https://github.com/Clinical-Genomics/orderportal/blob/master/new_parents2.png)

6. Press _Preview and submit the order_.