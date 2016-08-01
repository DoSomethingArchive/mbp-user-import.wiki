###Co-Marketing Partner Details

####Niche
- Data received as CSV based file via `machines@dosomething.org` gmail account.
- Data to processed and stored on `mbc-php` server at: `/opt/rabbit/mbp-user-import/data/Niche`

####After School
- Data received as CSV based file via `machines@dosomething.org` gmail account.
- Data processed and stored on `mbc-php` server at: `/opt/rabbit/mbp-user-import/data/AfterSchool`
- [Configuration Settings](https://github.com/DoSomething/mbc-user-import/blob/master/src/MBC_UserImport_Source_Niche.php#L39-L43) adjusted in `mbc-user-import` to support campaign signup as part of user data ingestion:

Values to update with each new campaign:

#####Email Templates:
  - `WELCOME_EMAIL_NEW_NEW = 'mb-niche-welcome_new-new_v1-1-1';`: Template maintained in MailChimp, distributed by Mandrill.
  - `WELCOME_EMAIL_EXISTING_NEW = 'mb-niche-welcome_existing-new_v1-1-0';`: Template maintained in MailChimp, distributed by Mandrill.
  - `WELCOME_EMAIL_EXISTING_EXISTING = 'mb-niche-welcome_existing-existing_v1-1-0';`: Template maintained in MailChimp, distributed by Mandrill.

#####IDs
  - `MOBILE_COMMONS_SIGNUP = 987654;`: Mobile Commons campaign `opt_in_path` ID.
  - `PHOENIX_SIGNUP = 4321;`: Phoenix node ID for campaign to signup to.