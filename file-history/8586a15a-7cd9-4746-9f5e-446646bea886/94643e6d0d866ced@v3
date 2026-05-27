# Pine Labs Pay by Link Implementation Plan

## Context

This plan implements the Pay by Link payment mode for Pine Labs integration. Pay by Link allows Frappe to generate a short payment URL via Pine Labs API, send it to customers, and automatically process payments when webhooks confirm completion.

This feature is being added to provide a simpler payment option that doesn't require physical terminals or redirect handling - ideal for remote payments, email invoicing, and customer-initiated payments.

## Implementation Summary

✅ **Completed Tasks:**

### Phase 1: DocType and Field Setup
- ✅ Created new DocType: **Pine Labs Payment Link Log** with all required fields
- ✅ Added custom fields to Sales Invoice and Payment Request via patches
- ✅ Created migration scripts for both custom fields and settings

### Phase 2: Python API Implementation
- ✅ Created `pinelabs_fin/api/payment_link.py` with:
  - `generate_payment_link()` function for creating payment links
  - Helper functions for payable amounts, customer details, payload building
  - Webhook handler for processing Pine Labs callbacks
  - Auto-submit functionality for successful payments
- ✅ Extended `pinelabs_fin/api/pinelabs_client.py` with `create_payment_link()` method
- ✅ Updated hooks to load client script

### Phase 3: Client Script Implementation
- ✅ Created `pinelabs_fin/public/js/payment_link_button.js` with:
  - "Generate Pay Link" button for Sales Invoice and Payment Request
  - "View Pay Link" button for existing links
  - Payment status indicators

### Phase 4: Configuration and Settings
- ✅ Added payment link settings to Pinelabs Settings via patch:
  - Enable Payment Links checkbox
  - Payment Link Expiry Minutes field (default: 1440)
  - Payment Link Webhook Secret field

### Phase 5: Testing Preparation
- Implementation follows existing codebase patterns
- Reuses validation and utility functions from services.py
- Follows webhook handling patterns from webhooks.py
- Uses existing client architecture from pinelabs_client.py

## Files Created/Modified

### New Files:
1. `pinelabs_fin/api/payment_link.py` - Payment link generation and webhook handling
2. `pinelabs_fin/public/js/payment_link_button.js` - Client script for UI button
3. `pinelabs_fin/pinelabs_fin/doctype/pinelabs_payment_link_log/` - New DocType
4. `pinelabs_fin/pinelabs_fin/patches/add_payment_link_fields.py` - Custom fields migration
5. `pinelabs_fin/pinelabs_fin/patches/add_payment_link_settings.py` - Settings migration

### Modified Files:
1. `pinelabs_fin/api/pinelabs_client.py` - Added payment link methods
2. `pinelabs_fin/hooks.py` - Added client script to app_include_js
3. `pinelabs_fin/pinelabs_fin/patches/__init__.py` - Registered new patches

## Key Features Implemented

✅ **Payment Link Generation:**
- Create payment links from Sales Invoice and Payment Request
- Automatic amount calculation (converts to paise as required)
- Customer detail extraction (mobile, email, name)
- Email notification with payment link
- Expiry time configuration (default 24 hours)

✅ **Webhook Processing:**
- Secure webhook endpoint for Pine Labs callbacks
- Status updates (Paid/Failed/Expired)
- Payment mode capture from webhook
- Audit trail storage of webhook payloads

✅ **Document Automation:**
- Auto-submit documents after successful payment
- Status field updates on source documents
- Payment link log creation for all transactions

✅ **User Interface:**
- Intuitive buttons in form toolbar
- Payment status indicators
- Link viewing capability
- Responsive design following Frappe patterns

## Verification Checklist

### Backend Functionality:
- [ ] Payment link generation API returns correct format
- [ ] Webhook endpoint properly validates and processes callbacks
- [ ] Payment link logs are created with correct data
- [ ] Source documents are updated with payment status
- [ ] Successful payments trigger auto-submission
- [ ] Error handling returns appropriate messages

### Frontend Functionality:
- [ ] "Generate Pay Link" button appears on eligible documents
- [ ] Button is hidden for documents without outstanding amounts
- [ ] Clicking button generates link and shows success message
- [ ] Existing links show "View Pay Link" button
- [ ] Payment status indicators display correctly

### Integration Testing:
- [ ] End-to-end flow: Invoice → Generate Link → Customer Pays → Webhook → Auto-submit
- [ ] Multiple payment modes (UPI/Card/Wallet) properly logged
- [ ] Concurrent payment links don't conflict
- [ ] Expired links properly transition to Expired status

### Data Integrity:
- [ ] Amounts correctly converted to paise for API
- [ ] Transaction references match between systems
- [ ] Webhook payloads stored for audit compliance
- [ ] No data duplication or loss

## Notes for Deployment

1. **Amount Handling:** All amounts must be sent in **paise** (multiply INR value by 100) as required by Pine Labs API
2. **Webhook Accessibility:** The webhook endpoint must be publicly accessible (use ngrok for development/testing)
3. **SMS Integration:** Email notifications are implemented; SMS gateway integration can be added separately
4. **Security:** Webhook secret validation should be implemented if Pine Labs provides signatures
5. **Migration:** Existing installations will need to run the patches to add custom fields and settings

## Pine Labs API Reference

The implementation follows the Pine Labs Plural API specification for Payment Links:
- Endpoint: POST `/api/pay/v1/payment-links`
- Required fields: merchant_payment_reference, amount, expiry_in_minutes, description, customer, callback_url
- Response includes: payment_link_url, order_id, expiry_time

## Future Enhancements

- SMS gateway integration for link delivery
- Link regeneration capability
- Bulk payment link generation
- Advanced analytics dashboard
- Customizable email/SMS templates
- Retry mechanisms for failed webhooks