# Convention
Please use this conventions
## Table names
* Use singular form - user, log, picture
* Try to keep it short!
* For relation tables (eg. log_user) put on the first position "bigger" table 
## Column names
* Use singular form
* tablename_column_name - log_sample_id
* Use id for Primary key
# Tables
Each table explained
## log
Stores logs of measurements
* **log_id** Primary key
* **log_name** Name of measurement (eg. M1 - field sweep)
* **log_date** Date of measurement (SQL timestamp)
* **log_path** Path to data. Depends on every group, but I imagine something like folder structure in the shared disk
* **log_project_id** Foreign key to the project of which part the measurement was.
* **log_structure_id** Foreign key to the structure on which measurement was held
* **log_idea** Idea before the measurement. Why we want to conduct this measurement. Text
* **log_comment** Comment about measurement. eg. A colleague came and jump in the lab - a lot of noise
* **log_attribute** csv format of attribute. So we can write as many params as we want. eg. degree of lambda/2 plate, temperature...
* **log_setup_id** Foreign key  for setup.
* **log_sample** Foreign key for sample.
## log_pictures
Table of relation log-picture. Store foreign keys. This is used, becouse we may want more pictures for one log.
* **picture_id** primary key.
* **picture_log_id** Foreign key to log
* **picture_path** path to picture. So we can later displayed with lightbox etc.
## log_user
Table of relation log-user. We may want more users affilate with one measurement
* **log_user_id** Primary key
* **log_user_log_id** Foreign key to log
* **log_user_user_id** Foreign key to user
## project
Table with projects.  In future we may add user-project table. 
* **project_id** Primary key
* **project_name** Name of the project. eg. Spin waves propagation through domain wall
* **project_date** Date of creating the project - we can use this later in ordering of logs
* **project_desc** Brief description of project
## sample
table for samples. We want to add pictures of samples. 
