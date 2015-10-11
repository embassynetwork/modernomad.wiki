These are the step to restoring the database from a backup and cleaning the user emails and passwords.

Get copy of recent database backup and save to folder inside your modernomad directory

` ./manage.py restore_backups <path/to/backup>`

` ./manage.py set_all_users youremail@address.com password fake_customer_id`