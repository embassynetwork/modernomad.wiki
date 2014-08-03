# Round 1

MVP for deploy of hosted version


Milestone 1: Embassy SF is running on this codebase

   * Network level content and templates
      * landing page
      * about text (learn more)
      * location page styling and links to external
   * Embassy SF
      * location landing page content
      * announcements field
      * stay page text
      * front page stay text
      * fix/check residents page
   * update receipt emails to include fees
   * fix layout of the totals column on reservation page
   * fix registration redirect for events and reservations
   * production/testing:
      * postgres
         * possibly db concatenation (reservations and accounts)
      * gnunicorn
      * supervisor
      * email testing
      * legit backups (tarsnap??)


Milestone 2:

   * manage page layout
   * availability object
   * add ability to view receipts on own reservations
   * options:

      * django-comlink
      * usa-e-pay
      * cool lock hacking

## Model planning
* Reservation model:
 * move reconcile.rate to reservation
 * move/add billing related methods
    * total_value() = total_nights() X rate
    * bill_amount() = sum of BillLineItems
    * genearte_bill() = Add the BillLineItems for this reservation
    * non_house_fees() = Fees where fee.paid_by_house = False
    * house_fees() = Fees where fee.paid_by_house = True
    * to_house() = total_value() - house_fees()
    * total_owed() = bill_amount() - Payments
    * is_paid() = total_owed() == 0 OR presence of COMP or PAID Payment
    * remove PAID status
 * add an adminNote field
* Reconcile model
 * rename to Payment
 * convert from 1to1 to foreign key
* add BillLineItem model
* add Fee model
* add LocationFee model

## Database and Data Migration

Starting with the non-centralized version of the DB from the SF embassy instance, 

* save a copy of the database and keep it aside
* then run the migrations for `core` app:

		modernomad$ ./manage.py migrate core
		 ! These migrations are in the database but not on disk:
		    <core: 0028_auto__del_field_reconcile_custom_rate__add_field_reconcile_rate>
		 ! I'm not trusting myself; either fix this yourself by fiddling
		 ! with the south_migrationhistory table, or pass --delete-ghost-migrations
		 ! to South to have it delete ALL of these records (this may not be good).

		modernomad$ ./manage.py migrate --delete-ghost-migrations
		Running migrations for core:
		 - Migrating forwards to 0037_remove_payment_rate.
		 > core:0028_auto__del_rename_field_reconcile_rate
		 > core:0029_auto__add_location__add_field_reservation_location__add_field_room_loc
		 > core:0030_set_initial_location
		 - Migration 'core:0030_set_initial_location' is marked for no-dry-run.
		 > core:0031_auto__add_field_location_ssid__add_field_location_ssid_password__add_f
		 > core:0032_auto__del_field_location_stripe_public_key__del_field_location_mailgun
		 > core:0033_auto__add_field_userprofile_city
		 > core:0034_auto__add_field_location_latitude__add_field_location_longitude__add_f
		 > core:0035_reconcile_to_payment
		 > core:0036_rate_move
		 - Migration 'core:0036_rate_move' is marked for no-dry-run.
		 > core:0037_remove_payment_rate
		The following content types are stale and need to be deleted:

		    core | reconcile

		Any objects related to these content types by a foreign key will also
		be deleted. Are you sure you want to delete these content types?
		If you're unsure, answer 'no'.

		    Type 'yes' to continue, or 'no' to cancel: yes

		---->>> Go with 'yes'`

* migrate Django-Gather: pull latest code (well, that should be from requirements.txt anyway). then:

		./manage.py migrate gather --fake 0009
		./manage.py migrate gather


## Configuration updates

* create at least one EventAdminGroup 
* set lat long properly in location object. 
* set header image
* go through and correct the initial location's fields (lat/long (37.7739268,-122.4293259), descriptive text, etc.). 
* Add house managers and residents to the embassysf location 
 
## Django Groups -> Foreign Keys
  The single site system used Django Groups for house admins and residents.  We will need to manually assign these when we migrate.

## Views++

* logic around making a reservation needs to include the fees and create the dependent objects (bills, whatever)
* reservation creation page needs to display an itemized set of fees, a la airbnb floating sidebar area. (or something else that works)
* emails for receipts (and maybe other emails?) need to account for new objects
* update manage page view to show fees, ability to customize the rate of a reservation
  * recalculate LocationFee objects if rate on reservation changes
* update bill and fees when when people edit unpaid reservations (manually edit things if they have already paid)
* create reports for bills and transactions per location, per date range, per location-date-range, per person.  

## Frontend
* frontend content 
* frontend layout updates

## Deploy and Testing
* Sandbox deploy
 * Testing emails (ak)
  * mailing lists
 * general functionality
* Deploy
 * url forwarding/rewrites for subdomains
* Production-proper deploy
 * use wsgi or whatever module so django and celery don't run in screen :-O

# Future

improvements (these should probably go in issues)
* ability to handle refunds after there have been fee distributions 
* ability to handle partial and complete refunds, including handling fees, through manage pages. 
* also need to handle what happens when there is a refund event and a FeeDistribution has already occurred?

Features and standalone
* new today page!!
* django-comlink email log
* membership - what is it and implement it. on boarding, payment, etc. 
* payment gateway stuff. 
* Production deploy
 * migrate database to postgres
 * do proper media handling
 