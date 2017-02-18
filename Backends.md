# Django MailTrail Backends
MailTrail backends are designed to integrate with existing applications just by simply changing the email backend to the Django equivalent that is currently being used. MailTrail simply acts as a middleware to capture emails before they are then passed on to the Django email backends.

## Usage
To use MailTrail email backends, you simply need to define the `EMAIL_BACKEND` variable in the `settings.py` of your Django project. All possible backends are:

### Console Backend
Equivalent to [Django Console Backend](https://docs.djangoproject.com/en/1.10/topics/email/#console-backend).

`EMAIL_BACKEND = 'mailtrail.backends.console.EmailBackend'`

### Database Backend
This is a custom backend that simply stores emails in the database and doesn't try to send any emails. This can be useful for debugging or building a funky internal mailing system, though you probably shouldn't.

`EMAIL_BACKEND = 'mailtrail.backends.database.EmailBackend'`
