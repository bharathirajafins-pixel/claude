# Plan: Terminal Payments in Split Mode Without Auto-Submit

## Context

Currently, when terminal payments (UPI/Card) are initiated in regular payment flow, they automatically submit the invoice when payment is approved. However, in split payment mode, users need to:

1. Make multiple payments (e.g., UPI + Card + Cash)
2. Wait for each terminal payment to complete
3. Manually click submit when all payments are done

The current implementation auto-submits when terminal payment is approved, which breaks the split payment workflow.

## Problem

In `_startTerminalPolling` (line 577), when payment status becomes "Approved", it automatically calls `_submit(modalEl, context, true)`. This behavior is inappropriate for split payments where users need to combine multiple payment methods before submitting.

## Solution

Modify the terminal payment flow to support split mode by:

1. Adding an `autoSubmit` parameter to control submission behavior
2. Tracking terminal payment completion per payment method
3. Providing visual feedback when terminal payments are approved
4. Enabling submit button only when all required payments are completed

## Implementation Plan

### 1. Modify `_startTerminalPolling` Function

**File:** `fin_pos/public/js/modules/pos/paymentModal.js`

**Changes:**
- Add `autoSubmit = true` parameter to function signature
- Replace auto-submit logic with conditional behavior
- When `autoSubmit` is false (split mode):
  - Stop polling
  - Show success message
  - Mark payment method as completed
  - Update payment state
  - Enable submit button if total is covered
  - DON'T call `_submit()`

**Code location:** Lines 559-595

### 2. Modify `_initiateTerminalPayment` Function

**File:** `fin_pos/public/js/modules/pos/paymentModal.js`

**Changes:**
- Add `autoSubmit = true` parameter to function signature
- Pass `autoSubmit` parameter to `_startTerminalPolling`
- Store `autoSubmit` preference in instance variable for later reference

**Code location:** Lines 456-544

### 3. Add Terminal Payment State Tracking

**File:** `fin_pos/public/js/modules/pos/paymentModal.js`

**Changes:**
- Add new instance variables to track terminal payment status:
  - `_terminalPaymentStatus`: Map of methodKey → status ('pending', 'approved', 'failed')
  - `_terminalPaymentAmounts`: Map of methodKey → approved amount
- Add helper methods:
  - `_setTerminalPaymentStatus(methodKey, status, amount)`
  - `_getTerminalPaymentStatus(methodKey)`
  - `_isTerminalPaymentComplete(methodKey)`

**Code location:** Add near line 10 (after existing instance variables)

### 4. Update Split Mode Terminal Initiation

**File:** `fin_pos/public/js/modules/pos/paymentModal.js`

**Changes:**
- In `_bindEvents` method (lines 958-978), modify the card/UPI button click handler
- Pass `autoSubmit: false` when calling `_initiateTerminalPayment` in split mode
- Detect split mode by checking if `context.method === 'split'`

**Code location:** Lines 958-978

### 5. Add Visual Feedback for Terminal Payments

**File:** `fin_pos/public/js/modules/pos/paymentModal.js`

**Changes:**
- Modify `_renderMethodCard` to show terminal payment status
- Add visual indicators for:
  - Terminal payment pending (spinner or "Processing...")
  - Terminal payment approved (checkmark or "Paid")
  - Terminal payment failed (error icon)
- Update `_refreshSummary` to reflect terminal payment status

**Code location:** Lines 873-937 and 1151-1183

### 6. Handle Multiple Terminal Payments

**File:** `fin_pos/public/js/modules/pos/paymentModal.js`

**Changes:**
- Ensure `_terminalPending` and `_terminalTransactionRef` can handle multiple concurrent terminal payments
- Use method-specific tracking instead of global state
- Allow multiple terminal payments to be initiated simultaneously

**Code location:** Lines 456-604

### 7. Update Submit Button Validation

**File:** `fin_pos/public/js/modules/pos/paymentModal.js`

**Changes:**
- Modify submit button validation to consider terminal payment status
- Only enable submit when:
  - All terminal payments are either approved or not initiated
  - Total payments cover the amount due
- Disable submit while any terminal payment is pending

**Code location:** Lines 1379-1395

## Key Files to Modify

1. **`fin_pos/public/js/modules/pos/paymentModal.js`**
   - Lines 10-20: Add terminal payment state tracking variables
   - Lines 456-544: Modify `_initiateTerminalPayment` 
   - Lines 559-595: Modify `_startTerminalPolling`
   - Lines 873-937: Update `_renderMethodCard` for visual feedback
   - Lines 958-978: Update split mode terminal initiation
   - Lines 1151-1183: Update `_refreshSummary` for terminal status
   - Lines 1379-1395: Update submit validation

## Testing Strategy

### Manual Testing Steps:

1. **Test Split Mode with Single Terminal Payment:**
   - Open payment modal in split mode
   - Click on card payment method
   - Complete terminal payment
   - Verify: Payment shows as "Paid", submit button becomes enabled
   - Click submit and verify invoice is created correctly

2. **Test Split Mode with Multiple Terminal Payments:**
   - Open payment modal in split mode
   - Click on UPI payment method and complete payment
   - Click on card payment method and complete payment
   - Verify: Both payments show as "Paid", submit button becomes enabled
   - Click submit and verify invoice includes both payments

3. **Test Split Mode with Mixed Payments:**
   - Open payment modal in split mode
   - Click on card payment method and complete payment
   - Add cash payment amount
   - Verify: Card shows as "Paid", cash shows amount, submit button enabled
   - Click submit and verify invoice includes both payments

4. **Test Regular Payment Mode (Regression):**
   - Open payment modal in regular UPI mode
   - Complete terminal payment
   - Verify: Auto-submit still works as before

5. **Test Error Handling:**
   - Initiate terminal payment in split mode
   - Cancel or fail the terminal payment
   - Verify: Error message shown, can try again or switch payment method

### Expected Behavior:

- **Split Mode + Terminal Payment Approved:**
  - Payment method shows "Paid" status
  - Submit button becomes enabled (if total covered)
  - Invoice NOT auto-submitted
  - User can add more payments or click submit

- **Regular Mode + Terminal Payment Approved:**
  - Payment method shows success
  - Invoice auto-submitted (existing behavior)
  - Modal closes and cart cleared

- **Split Mode + Terminal Payment Pending:**
  - Payment method shows "Processing..." status
  - Submit button disabled
  - User can switch payment methods (cancels pending payment)

## Verification

After implementation, verify:

1. ✅ Terminal payments work in split mode without auto-submit
2. ✅ Multiple terminal payments can be combined in split mode
3. ✅ Visual feedback shows terminal payment status clearly
4. ✅ Submit button validation considers terminal payment status
5. ✅ Regular payment mode auto-submit still works (regression test)
6. ✅ Error handling works for failed terminal payments
7. ✅ User can switch payment methods while terminal payment is pending