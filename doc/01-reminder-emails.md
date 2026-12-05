# Appointment reminder emails

Customers get an email reminder before their appointment, sent from the shop's own mailbox. They can reply to it to confirm or reschedule. The appointment is attached, so it can be added to their calendar.

## Who gets one

A reminder is sent for an appointment when:

* its status is one that gets reminders (usually Scheduled),
* the customer has an email address in QuickBooks, and
* reminders haven't been turned off for that customer.

Call-outs never get one.

## When it's sent

By default, the day before the appointment at 4 PM, and only during the day. Reminders aren't sent when the appointment is only a couple of hours away.

* An appointment booked after its reminder time gets one right away.
* **Rescheduling** an appointment sends a new reminder for the new time.
* A customer never gets two reminders for the same appointment time.

## On the appointment page

The **Reminder email** line says whether it was sent (when, and to which address), when it will be, or why it won't be, for example *the customer has no email address in QuickBooks*.

* **Send now** sends it right away.
* **Send again** sends another one, after asking you to confirm.

If a send fails, it's tried again automatically, up to 3 times. After that, use **Send again**.

## Turning reminders off for a customer

If a customer doesn't want reminders, open their page and click **Turn off** next to reminders. **Turn on** starts them again. The email's footer tells customers to reply if they'd rather not get them.

## Changing the email

The wording is set by an administrator in the plugin's settings, with placeholders for the customer, day, time and shop details (and the vehicle, with vehicles installed).
