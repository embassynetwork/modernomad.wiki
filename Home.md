# Welcome to the modernomad wiki!
we're doing some hacking this (2014) summer! [summer of code love](summerofcodelove)

## When Testing
Use this simple script to NOT spam everyone AND login as anyone:  
     
		modernomad$ ./manage.py shell
		from django.contrib.auth.models import User
		for u in User.objects.all():
		   u.email='jsayles@gmail.com'
		   u.set_password('password')
		   u.profile.customer_id = 'blah'
		   u.save()
