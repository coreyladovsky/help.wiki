## Users

column name###  | data type### | details###
--- | --- | ---
id | integer | null false, primary key
first_name | string | null false
last_name | string | null false 
email | string | null false 
password_digest | string | null false 
session_token | string | null false 
zip_code | string | null false
birthday | date | optional 
profile_pic | string | optional 
created_at | datetime | not null
updated_at | datetime | not null


## Businesses 
column name###  | data type### | details###
--- | --- | ---
id | integer | null false, primary key 
name | string | null false
address | string | null false 
phone_number | string | null false 
profile_pic  | string | null false 
website | string | optional 
category | string | null false 
stars | integer | optional
cuisine | string | optional 
price_range | integer | optional 
delivery | boolean | optional
noise_level | integer | optional
created_at | datetime | null false 
updated_at | datetime | null false 

## Reviews 
column name###  | data type### | details###
--- | --- | ---
id | integer | null false, primary key 
user_id | integer | null false, foreign key
business_id | integer | null false, foreign key
rating | integer | null false 
body | text | null false 
timestamp | date | null false 
created_at | datetime | null false 
updated_at | datetime | null false 

## Photos 
column name###  | data type### | details###
--- | --- | ---
id | integer | null false, primary key
user_id | integer | null false, primary key
business_id | integer | null false, primary key 


## Scheudule
column name###  | data type### | details###
--- | --- | ---
 id  | integer | null false, primary key 
business_id | integer | optional, foreign_key 
monday | boolean | null false 
mon_start_time | integer | null false 
mon_end_time | integer | null false 
tuesday | boolean | null false 
tue_start_time | integer | null false 
tue_end_time | integer | null false
wednesday | boolean | null false 
wed_start_time | integer | null false 
wed_end_time | integer | null false
thursday | boolean | null false 
thur_start_time | integer | null false 
thur_end_time | integer | null false
friday | boolean | null false 
fri_start_time | integer | null false 
fri_end_time | integer | null false
saturday | boolean | null false 
sat_start_time | integer | null false 
sat_end_time | integer | null false
sunday | boolean | null false 
sun_start_time | integer | null false 
sun_end_time | integer | null false
