# Round 1

MVP for deploy of hosted version

## Model planning
* Reservation model:
 * move reconcile.rate to reservation
 * move/add billing related methods
    * total_value() = total_nights() X rate
    * bill_amount() = total_value() + non_house_fees()
    * non_house_fees() = Fees where fee.paid_by_house = False
    * house_fees() = sum of Fees where fee.paid_by_house = True
    * to_house() = total_value() - house_fees()
    * total_owed() = bill_amount() - Payments
    * migrate PAID status to a function of Payments
    * COMP or PAID = presence of Payment with that status
 * add an adminNote field
* Reconcile model
 * rename to Payment
 * convert from 1to1 to foreign key
* add Fee model
* add LocationFee model
* add FeeCollection model
* add FeeDistribution model 
* add AdminNote model

## Data Migration
* Every Reconcile.rate -> reservation.rate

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
 