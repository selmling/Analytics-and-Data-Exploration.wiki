To run a django dev server and leave it running after you exit out of the terminal, follow these steps:

- run 
```bash
screen
```
- run
```bash
python manage.py runserver "IP"
```

- then press ctrl+a and press d to exit screen

- when you log back in, simply go back in and type screen -r to take control again

Check out this link for instructions:  

https://stackoverflow.com/questions/1188542/django-runserver-permanent
