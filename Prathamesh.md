# Dataset 1
***
## [Telco Customer Churn](https://github.com/TeamEpicProjects/Customer-Churn-Prediction.wiki.git)

## **Data Exploration**
*Data exploration helps create a more straightforward view of datasets rather than pouring over thousands of figures in unstructured data.* 
 Here is the **Data dictionary** for Telco Customer Churn - dataset 1.
***
**S. No.**|	**Column Name** | **Definition** | **Data type** | **Possible values** | **Required?** |
----- | ----------- | ------------ | ------------ | ------------------ | ---------------- |
1 |	CustomerID |	Unique Id given to every customer |	object |	5196-WPYOW, 8189-HBVRW |	No|
2 |	Count |	Number of account per customer |	float64 |	1, 1 |	No|
3 |	Country |	Country where the customer lives |	object |	United States', nan |	No|
4 |	State |	State where customer lives |	object | California', nan |	No|
5 |	City |	city where customer lives |	object | "Paso Robles', 'Los Angeles', 'Potrero', ..., 'Long Barn', 'Mount Hermon', 'Gerber' | No|
6 |	Zip Code |	Zip-Code of customer place |	float64 |	93446., 90005., 91963....  |	No|
7 |	Lat Long | Geographic co-ordinates of customer place both on X-axis & Y-axis |	object | "35.634222, -120.728341', '34.059281,-118.30742' | No |
8 |	Latitude | Geographic co-ordinates of customer place both on Y-axis | float64 |	35.634222, 34.059281, 32.619465, ..., |	No |
9 | Longitude |	Geographic co-ordinates of customer place both on X-axis & Y-axis | float64 | -E11-120.728341, -118.30742 , -116.593605, ..., E11.728341, -118.30742 , -116.593605, ..., D10 |Yes |
10 | Gender | Gender of customer | object | Male', 'Female', nan | Yes |
11 | Senior Citizen | Whether the customer is a senior citizen or not | object | No', 'Yes', nan |	Yes |
12 | Partner | Whether customer partner use it or not |	object | Yes', 'No', nan |	Yes |
13 |	Dependents |	Whether customer dependents use it or not |	object |	Yes', 'No', nan |	Yes |
14 |	Tenure Months |	Total No of months since customer have started using the services |	float64 |	67., 53., 48.,  1..........,0 | Yes |
15 |	Phone Service |	Whether the customer is using the phone services or not |	object |	Yes', 'No', nan |	Yes |
16 | Multiple Lines |	Whether the customer is using single line or multiple lines |	objects |	No', 'Yes', 'No phone service', nan |	Yes |
17 | Internet Service | Whether the customer is using net services or not and mode of transmission of net | object | DSL', 'Fiber optic', 'No', nan | Yes|
18 |	Online Security | Whether the customer is protected against the online threat or not | object |	Yes', 'No', 'No internet service', nan	| Yes |
19 |	Online Backup |	Whether online backup is provided to the customer or not |	object	 | Yes', 'No', 'No internet service', nan |	Yes |
20 |	 Device Protection |	Whether customer device is protected or not |	object	 | No', 'Yes', 'No internet service', nan |	Yes |
21 |	 Tech Support |	Whether Technical Support is provided to the customer or not | object |	Yes', nan, 'No', 'No internet service'	| Yes |
22 |	Streaming TV |	Whether TV streaming is included or not	| object |	Yes', nan, 'No', 'No internet service' |	Yes |
23 |	Streaming Movies | 	Whether TV streaming is included or not |	object |	Yes', nan, 'No', 'No internet service' |	Yes |
24 |	Contract | Validity/Duration of the plan |	object	| One year', 'Month-to-month', 'Two year', nan |	Yes |
25 |	Paperless Billing |	Mode of billing is paperless or not/online |	object |	No', 'Yes', nan |	Yes |
26 | Payment Method | Ways by which customer can pay the payment | object | Mailed check', 'Electronic check', 'Credit card (automatic)', 'Bank transfer (automatic)', nan |	Yes |
27 |	Monthly Charges | How much customer is paying on monthly basis |	float64	| 60.05, 90.8, 78.75, ..., 48.65, 86.95, 62.7 |	Yes |
28 |	Total Charges |	Total payment paid by customer since the beginning |	object |	3994.05', '4921.2', '3682.45', ..., '7061.65', '1704.95', '2791.5' |	Yes |
29 |	CLTV |	Average revenue generated from customers over the entire lifetime of their account |	float64	 |6148., 5249., 2257., ..., 5322., 3758., 4305 |	Yes |
30 |	Churn Reason |	Reason for discontinuing the services |	object	 | "nan, 'Attitude of support person', 'Competitor made better offer', 'Moved', 'Attitude of service provider', 'Limited range of services', 'Product dissatisfaction', 'Competitor had better devices', 'Extra data charges', "Don't know", 'Competitor offered more data', 'Competitor offered higher download speeds', 'Price too high', 'Service dissatisfaction', 'Lack of affordable download/upload speed', 'Long distance charges', 'Network reliability', 'Lack of self-service on Website', 'Poor expertise of phone support', 'Poor expertise of online support', 'Deceased'"| 	No |
31 |	Churn Value |	Whether customer continued with the services or discontinued it |	float64	 | 0.,  1., nan |	Yes |

***
# Dataset 2
## [ChurnTrainDataset](https://github.com/TeamEpicProjects/Customer-Churn-Prediction/blob/main/data/2/ChurnTrainDataset.csv.csv)

### **Data Dictionary**


|**_`S. No`_.**|	**_`Column Name`_** |	****_`Definition`_**** |	**_`data_type`_** |	**_`Possible Values`_** |
|--------	| ----------------- 	| ----------------- 	| ----------------- | ----------------- |
|0|	state |	State where the customer lives |	object |	OH', 'NJ', 'OK', 'MA', 'MO', 'LA', 'WV', 'IN', 'RI', 'IA', 'MT', NY', 'ID', 'VA', 'TX', 'FL', 'CO', 'AZ', 'SC', 'WY', 'HI', 'NH', 'AK', 'GA', 'MD', 'AR', 'WI', 'OR', 'MI', 'DE', 'UT', 'CA', 'SD',  'NC', 'WA', 'MN', 'NM', 'NV', 'DC', 'VT', 'KY', 'ME', 'MS', 'AL', 'NE', 'KS', `nan`, 'TN', 'IL', 'PA', 'CT', 'ND' |
|1|	account_length|	number of days account active|	float64|	1.0  to 243.0, `nan`
|2|	area_code|	Customer's phone number's three-digit area code|	object|	area_code_415', 'area_code_408', 'area_code_510', `nan`
|3|	international_plan|	whether the customer has an international_plan or not..|	object|	no', 'yes'
|4|	voice_mail_plan|	whether the customer has a voice plan or not.|	object|	yes', 'no', `nan`
|5|	number_vmail_messages|	Average number of voice mail messages.|	float64|	0.0  - 52.0, `nan`
|6|	total_day_minutes|	Total number of calling minutes used during the daytime|	float64|	0.0  - 351.5,  `nan`
|7|	total_day_calls|	Total number of calls used in daytime|	float64|	0.0  - 165.0,  `nan`
|8|	total_day_charge|	A total number of calling costs in the daytime.|	float64|	0.0  - 59.76, `nan`
|9|	total_eve_minutes|	Total number of calling minutes used during the evening|	float64|	0.0  - 359.3,  `nan`
|10|	total_eve_calls|	Total number of calls  used in the evening.|	float64|	0.0  - 170.0,  `nan`
|11|	total_eve_charge|	Total charges of  evening time calls|	float64|	0.0  - 30.54, nan
|12|	total_night_minutes|	Total number of calling minutes used during the night time|	float64|	0.0  - 395.0,  `nan`
|13|	total_night_calls|	Total number of calls used in a night.|	float64|	0.0 -  175.0, `nan`
|14|	total_night_charge|	Total charges in night calls|	float64|	0.0 -  17.77, `nan`
|15|	total_intl_minutes|	Total numbe of international calls per minute|	float64|	0.0  -  20.0,  `nan`
|16|	total_intl_calls|	Number of international calls|	float64|	0.0  -  20.1,  `nan`
|17|	total_intl_charge|	Total cost  of international calls|	float64|	0.0  -  5.4 ,  `nan`
|18|	number_customer_service_calls|	Number of calls for customer service|	float64|	0.0  -  9.0 ,  `nan`
|19|	churn|	whether the customer will continue service or not|	object|	no', 'yes', `nan`


