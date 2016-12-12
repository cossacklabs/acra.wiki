# Clone repo
```
git clone https://github.com/django/djangoproject.com.git
```

# Install acrawriter
```
pip install acrawriter
```

# Save AcraServer public key to settings as `ACRA_SERVER_PUBLIC_KEY`
```
# djangoproject/settings/common.py
import json
import os
from base64 import b64decode
.
.
.
ACRA_SERVER_PUBLIC_KEY = b64decode(SECRETS.get('acra_server_public_key'))
```

# Create conf/secrets.json and paste AcraServer public key as base64 string
```
{
    . . .
    "acra_server_public_key": "VUVDMgAAAC1w3M1uArNP+AWNhmOi6+bR6SXadlPbAh3XFnBuOnLziPeHn70T"
    . . .
}

```

# Use model fields from acrawriter.django module
```
# blog/models.py
. . .
import acrawriter.django
. . .

class Entry(models.Model):
    . . .
    headline = acrawriter.django.CharField(max_length=200)
    summary = acrawriter.django.TextField()
    summary_html = acrawriter.django.TextField()
    body = acrawriter.django.TextField()
    body_html = acrawriter.django.TextField()
    author = acrawriter.django.CharField(max_length=100)
    . . .

```
```
# members/models.py
. . .
import acrawriter.django
. . . 
 
 
class IndividualMember(models.Model):
    email = acrawriter.django.EmailField(unique=True)
    contact_email = acrawriter.django.EmailField()
    billing_email = acrawriter.django.EmailField(blank=True, help_text='If different from contact email.',)
    . . .
```
# Run migrations
```
python manage.py makemigrations
python manage.py migrate
```
# Update database connection settings
Now your app should connect to local AcraProxy. Run AcraProxy on the same port as before and change db_host/trac_db_host in your conf/secrets.conf to 127.0.0.1
```
{ 
  "secret_key": "xyz",
  "db_host": "127.0.0.1",
  "trac_db_host": "127.0.0.1",
  "acra_server_public_key": "VUVDMgAAAC1w3M1uArNP+AWNhmOi6+bR6SXadlPbAh3XFnBuOnLziPeHn70T"
}
```
# Add acrawriter to requirements/common.txt
```
. . .
stripe==1.43.0
Sphinx==1.4.9
acrawriter==1.0.0
```
# Done