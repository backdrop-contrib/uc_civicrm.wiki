## Developers' notes

### Note from @eileenmcnaughton in 2014: 

 - @todo - use `_uc_civicrm_get_locations()`
to specify location type rather than hard-coded names & build a form to set the
types

### Notes from @artfulrobot Jan 2019:

- I have updated this to work with CiviCRM v5.4 as many things had become broken
  in the time since the last release. I cannot guarantee that I have tested
  every part of it, but contacts are being added/updated and purchases are being
  logged in CiviCRM as contributions again now. I incorporated some of the
  patches submitted in the github issue queue, but most of those are since
  absorbed in a bigger refactor.

- The logic of finding an existing contact for an order is not ideal and not
  well documented. It ought to use CiviCRM's dedupe rules to help find a
  contact, and ideally it could check for and use Systopia's Xtended Contact
  Matcher plugin, if it is available. There are questions over who the contact
  is if the billing and delivery and logged-in-user details are different.
