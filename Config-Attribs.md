Server Side:
on Centre page:

For PrasadamCoupon:
Configuration for enabling extra items in coupon :
  attrName : ENABLE_COUPON_EXTRA_ITEMS
  attr type : System
then , set attrval to Yes/No.
(todo: this should be in dep config page not @ centre level)

Donation Module:
attribute name used for eDTR pending  reminder : 'ENABLE_PENDING_EDTR_REMINDER'

** centre level attribute for autReceiptno steps : 
 http://localhost:8080/ics/centre/list - click create AttrBtn -> 
     AttributeName --- GET_FY_EXPANDED_FORM
     Category ---- System

then refresh the page and choose a centre and set attrvalue to 'Yes'

-- Donor Address Mandatory 
     Attribute.findByNameAndDomainClassNameAndCategoryAndType('DONOR_ADDR_MUST','Centre','System','System')
