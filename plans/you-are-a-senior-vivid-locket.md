# Workflow Pro Engine Email Notification System MVP - Implementation Plan

## Context

Frappe's default workflow email system has critical problems: emails are sent to ALL users in a role (spam), emails fail silently in background jobs, and no logging or retry mechanism exists. This plan implements a custom email notification system that bypasses Frappe's default system with reliable delivery, targeted notifications, and comprehensive logging.

## Architecture Overview

The email notification system integrates seamlessly with existing Workflow Pro Engine architecture:

- **Service Layer**: New `services/notifications.py` following existing service patterns
- **Event Integration**: Extends existing `track_workflow_state_change()` function
- **Doctype Extension**: Adds `assigned_to` field to existing Workflow State Log
- **New Doctype**: Workflow Email Log for comprehensive email tracking
- **Async Processing**: Uses `frappe.enqueue()` for background email sending with retry logic

**Integration Flow**:
```
Document Events → events/workflow_state_tracking.py → services/state_logs.py::track_workflow_state_change() → services/notifications.py::handle_workflow_notification() → Email Engine → Workflow Email Log
```

## Doctype Modifications

### 1. Modify Workflow State Log Doctype

**File**: `workflow/workflow_pro_engine/doctype/workflow_state_log/workflow_state_log.json`

**Add field after line 92** (after `transition_action` field):
```json
{
 "fieldname": "assigned_to",
 "fieldtype": "Link",
 "label": "Assigned To",
 "options": "User"
}
```

**Update field_order array** (insert after "transition_action"):
```json
"field_order": [
 "reference_doctype",
 "reference_name",
 "workflow",
 "workflow_state",
 "entered_on",
 "exited_on",
 "time_in_state",
 "changed_by",
 "transition_action",
 "assigned_to",
 "sla_config",
 "sla_duration",
 "due_on",
 "is_overdue",
 "breached_on",
 "is_current_state"
]
```

### 2. Create Workflow Email Log Doctype

**Directory**: `workflow/workflow_pro_engine/doctype/workflow_email_log/`

**Files**: `workflow_email_log.json`, `workflow_email_log.py`, `__init__.py`

**Key Fields**:
- `reference_doctype` (Link, required)
- `reference_name` (Dynamic Link, required)
- `recipient` (Link to User, required)
- `subject` (Data, required)
- `status` (Select: Queued/Sent/Failed, required)
- `retry_count` (Int, default: 0)
- `error_message` (Text)
- `created_on` (Datetime, required)
- `sent_on` (Datetime)
- `workflow` (Link to Workflow)
- `workflow_state` (Link to Workflow State)

## Service Layer Implementation

### Create services/notifications.py

**File**: `workflow/workflow_pro_engine/services/notifications.py`

**Core Functions**:

1. **`get_next_approver(doc)`** - Determine next approver using simple MVP logic:
   - Get current workflow state's allowed roles
   - Return first user from role
   - Fallback to document owner

2. **`update_state_log_assignment(reference_doctype, reference_name, assigned_to)`** - Update assigned_to field in current Workflow State Log

3. **`create_email_log(...)`** - Create email log entry with status "Queued"

4. **`update_email_log(log_name, status, error_message)`** - Update email log status and error details

5. **`send_workflow_email(...)`** - Core email sending function using `frappe.sendmail()`

6. **`enqueue_email(...)`** - Create email log and enqueue background job via `frappe.enqueue()`

7. **`process_email_queue(...)`** - Background processor with retry logic (max 3 attempts)

8. **`handle_workflow_notification(doc, previous_state)`** - Main entry point that orchestrates the notification flow

### Modify services/state_logs.py

**File**: `workflow/workflow_pro_engine/services/state_logs.py`

**Add import** (after line 13):
```python
from workflow.workflow_pro_engine.services.notifications import handle_workflow_notification
```

**Modify `create_state_log()` function** (after line 105, before return):
```python
# Trigger notification after state log is created
handle_workflow_notification(
    frappe.get_doc(reference_doctype, reference_name),
    previous_state=None
)
```

**Modify `track_workflow_state_change()` function** (after line 157, before return):
```python
# Trigger notification after state change
handle_workflow_notification(
    doc,
    previous_state=previous_state
)
```

### Add Exception Class

**File**: `workflow/workflow_pro_engine/utils/exceptions.py`

**Add after line 14**:
```python
class EmailNotificationError(WorkflowProError):
    pass
```

## Email Engine Design

### Async Processing Architecture

**Three-tier architecture**:
1. **Enqueue Layer** (`enqueue_email()`): Creates log entry, enqueues background job, returns immediately
2. **Processing Layer** (`process_email_queue()`): Background job with retry logic, updates log status
3. **Sending Layer** (`send_workflow_email()`): Core email sending using `frappe.sendmail()`

### Retry Logic

**Configuration**:
- Max retries: 3
- Queue: "short"
- Timeout: 300 seconds
- Retry on failure until max attempts exceeded

**Flow**: Queued → Processing → Sent/Failed → (if failed) Retry → (after max retries) Failed

### Error Handling

**Strategy**:
- Log all errors using `frappe.log_error()`
- Update email log with error messages
- Retry on transient errors
- Never block main workflow process
- Graceful degradation on failures

## File Structure

```
workflow/workflow_pro_engine/
├── doctype/
│   ├── workflow_state_log/
│   │   ├── workflow_state_log.json          [MODIFY]
│   │   ├── workflow_state_log.py
│   │   └── __init__.py
│   └── workflow_email_log/                   [NEW]
│       ├── workflow_email_log.json
│       ├── workflow_email_log.py
│       └── __init__.py
├── services/
│   ├── __init__.py
│   ├── state_logs.py                         [MODIFY]
│   ├── bulk_actions.py
│   ├── settings.py
│   ├── logging.py
│   ├── sla.py
│   └── notifications.py                      [NEW]
├── utils/
│   ├── __init__.py
│   ├── exceptions.py                         [MODIFY]
│   └── workflow.py
└── __init__.py
```

## Demo Flow

**Example: Purchase Order Approval**

1. **User creates Purchase Order PO-001**
2. **Workflow state changes**: Draft → Pending Approval
3. **System detects state change** via `track_workflow_state_change()`
4. **Approver resolution**: Finds "Purchase Manager" role, gets first user "manager@example.com"
5. **State log assignment**: Updates Workflow State Log with `assigned_to: manager@example.com`
6. **Email enqueue**: Creates Workflow Email Log (status: Queued), enqueues background job
7. **Background processing**: Worker picks up job, sends email via `frappe.sendmail()`
8. **Success**: Updates Workflow Email Log (status: Sent, sent_on: timestamp)
9. **Manager receives email** with document link and action required notification
10. **Manager approves document**, process repeats for next state

## Implementation Order

### Phase 1: Foundation
1. Create Workflow Email Log doctype
2. Modify Workflow State Log doctype (add `assigned_to` field)
3. Add `EmailNotificationError` exception class

### Phase 2: Core Service
4. Create `services/notifications.py` with helper functions
5. Implement email engine functions (`send_workflow_email`, `enqueue_email`, `process_email_queue`)

### Phase 3: Integration
6. Modify `services/state_logs.py` to integrate notifications
7. Implement `handle_workflow_notification()` main handler

### Phase 4: Testing
8. Unit test individual functions
9. Integration test with real workflow transitions
10. Manual testing with email delivery verification

## Critical Files

- `workflow/workflow_pro_engine/services/notifications.py` - Core notification service
- `workflow/workflow_pro_engine/services/state_logs.py` - Integration point
- `workflow/workflow_pro_engine/doctype/workflow_email_log/workflow_email_log.json` - Email tracking doctype
- `workflow/workflow_pro_engine/doctype/workflow_state_log/workflow_state_log.json` - State log modification
- `workflow/workflow_pro_engine/utils/exceptions.py` - Exception handling

## Verification

**Testing Steps**:
1. Create document with workflow enabled
2. Verify Workflow State Log created with `assigned_to` field populated
3. Verify Workflow Email Log created with status "Queued"
4. Verify email received by assigned approver
5. Verify Workflow Email Log updated to status "Sent"
6. Test retry logic with temporary SMTP failure
7. Verify error handling and logging for failed emails

**Success Criteria**:
- Emails sent only to assigned approver (not all role members)
- All email attempts logged in Workflow Email Log
- Failed emails retry up to 3 times
- Silent failures eliminated - all errors captured in logs
- Workflow transitions not blocked by email failures