## Telco_Customer_Churn_data_Set_1 Data Dictionary(Day-1)
###  0   Customer ID  
     * Unique Id given to every customer       
     * Data Type-object
     * Eg-5196-WPYOW	 
###  1   Count  
     * Number of account per customer            
     * Data Type-float64
     * Eg-1.0
###  2   Country  
     * Country where customer lives         
     * Data Type-object 
     * Eg-United States
###  3   State 
     * State where customer lives                
     * Data Type-object
     * Eg-California 
  ### 4   City  
     * State where customer lives                
     * Data Type-object 
     * Eg-Los Angeles
###  5   Zip Code   
     * Zip-Code of customer place         
     * Data Type-float64
     * Eg-90005.0
###  6   Lat Long 
     * Geographic co-ordinates of customer place both on X-axis & Y-axis           
     * Data Type-object 
     * Eg-35.634222, -120.728341
###  7   Latitude  
     * Geographic co-ordinates of customer place both on Y-axis          
     * Data Type-float64
     * Eg-35.634222, 
 ### 8   Longitude 
     * Geographic co-ordinates of customer place both on X-axis           
     * Data Type-float64
     * Eg--120.728341
###  9   Gender  
     * Gender of customer         
     * Data Type-object 
     * Eg-Male
###  10  Senior Citizen
     * Whether customer is a senior citizen or not     
     * Data Type-object 
     * Eg-Yes
###  11  Partner  
     * Whether customer partner use it or not                 
     * Data Type-object 
     * Eg-No
 ### 12  Dependents
     * Whether customer dependents use it or not           
     * Data Type-object 
     * Eg-No
###  13  Tenure Months
     * Total No of months since customer have started using the services        
     * Data Type-float64
     * Eg-57 Months
 ### 14  Phone Service
     * Whether customer is using the phone services or not        
     * Data Type-object 
     * Eg-Yes(In case he is using the phone services)
 ### 15  Multiple Lines 
     * Whether customer is using single line or multiple line.       
     * Data Type-object 
     * Eg-Single line
###  16  Internet Service 
     * Whether customer is using net services or not and mode of transmission of net   
     * Data Type-object 
     * Eg-Optic Fiber
###  17  Online Security  
     * Whether customer is protected against online threat or not   
     * Data Type-object 
     * Eg-Yes
###  18  Online Backup
     * Whether online backup is provided to customer  or not        
     * Data Type-object 
     * Eg-Yes
###  19  Device Protection  
     * Whether customer device is protected or not 
     * Data Type-object 
     * Eg-Yes
###  20  Tech Support 
     * Whether Tech Support is provided to customer  or not               
     * Data Type-object 
     * Eg-No(If tech support is not provided)
###  21  Streaming TV   
     * Whether TV streaming is included or not     
     * Data Type-object 
     * Eg-No(If it's not included)
###  22  Streaming Movies  
     * Whether TV streaming is included or not     
     * Data Type-object 
     * Eg-Yes(If it's included)
###  23  Contract 
     * Validity of the plan           
     * Data Type-object 
     * Eg-One month
###  24  Paperless Billing  
     * Mode of billing is paperless or not   
     * Data Type-object 
     * Eg-Yes(if it's paperless)
###  25  Payment Method 
     * Ways by which customer can pay the payment      
     * Data Type-object 
     * Eg-Credit Card
###  26  Monthly Charges 
     * How much customer is paying on monthly basis   
     * Data Type-float64
     * Eg-70$
###  27  Total Charges 
     * Total payment paid by customer since the beginning      
     * Data Type-object 
     * Eg-3567$
###  28  CLTV 
     * Average revenue generated from customer over the entire lifetime of their account                
     * Data Type-float64
     * Eg-6353$
###  29  Churn Reason 
     * Reason for discontinuing the services       
     * Data Type-object
     * Eg-Attitude of support person	 
###  30  Churn Value  
     * Whether customer  continued with the services or discontinued it       
     * Data Type-float64
     * Eg-1.0(In case customer discontinued it with the services)

## Churn_train_data_set_2 data dictionary(DSay-1)

### 0   state 
     * State where customer lives                             
     * Data Type-object
     * Eg-NJ
###  1   account_length                    
     * Data Type-float64
     * Eg-107.0
###  2   area_code 
     * Areacode of customer place                       
     * Data Type-object
     * Eg-area_code_415	 
###  3   international_plan  
     * Whether international plan included or not              
     * Data Type-object 
     * Eg-Yes(If included)
###  4   voice_mail_plan 
     * Whether customer can send voice mail or not               
     * Data Type-object 
     * Eg-Yes(If included)
###  5   number_vmail_messages    
     * Number of voive mail send by customer      
     * Data Type-float64
     * Eg-23
###  6   total_day_minutes 
     * Number of minute used by customer in a day                
     * Data Type-float64
     * Eg-163
###  7   total_day_calls
     * Number of calls made by customer in a day                 
     * float64
     * Eg-121
###  8   total_day_charge 
     * Total telecommunication bill for a day               
     * float64
     * Eg-27$
###  9   total_eve_minute
     * Number of minute used by customer in evening time                 
     * float64
     *  Eg-195
###  10  total_eve_calls   
     * Number of calls made by customer in evening                
     * float64
     * Eg-103
###  11  total_eve_charge   
     * Total telecommunication bill for evening time              
     * float64
     * Eg-17$
###  12  total_night_minutes 
     * Number of minute used by customer in night time              
     * float64
     * Eg-168
###  13  total_night_calls  
     * Number of calls made by customer in night              
     * float64
     * Eg-101
###  14  total_night_charge 
     * Total telecommunication bill for night time              
     * float64
     * Eg-13$
###  15  total_intl_minutes 
     *Total number of international minute used by customer                 
     * float64
     * Eg-13
###  16  total_intl_calls 
     * Total number of international of calls made by customer                       
     * float64
     * Eg-3
###  17  total_intl_charge 
     * Total charges paid by customerfor international call                
     * float64`
     * Eg-$$
###  18  number_customer_service_calls   
     * Total Number of calls made by customer to customer care for services  
     * float64
     * Eg-1 
###  19  churn                            
     * Whether customer  continued with the services or discontinued it       
     * Data Type-object 
     * Eg-1.0(In case customer discontinued it with the services) 
