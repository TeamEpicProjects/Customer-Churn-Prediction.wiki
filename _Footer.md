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
