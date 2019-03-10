# Test plan

## Models and Fixtures loading correctly
1. Remove old database
`rm db.sqlite3`
2. Perform migrations
`python manage.py migrate`

## Basic django functions
test.zip and csv are standard reciter package, with reduced number of ayahs imported good place to store these files is gitignored /staticfiles

[Full reciter packages](https://trello.com/c/nC2Ee0NY/7-general-info) also can be used

1. `python manage.py check`
2. Create superuser
`python manage.py createsuperuser`
3. `python manage.py runserver`

## Adding Reciter
1.  Log in to django admin panel http://127.0.0.1:8000/admin/ Using provided username and password
2. Click Add reciter button
    - fill all fields
    - use  [test-ayat-segments.csv](https://trello-attachments.s3.amazonaws.com/5a87468788f623e91a768e93/5c8571f6e4585b6e863002c3/080d1c67d1a6bec1c848a87c4fd1478f/test-ayat-segments.csv) as Segments file
    - use [test.zip](https://trello-attachments.s3.amazonaws.com/5a87468788f623e91a768e93/5c8571f6e4585b6e863002c3/f3a295f031f48bc299984512cc7cf6f7/test.zip) as Audio zip file

3. Click on imported Reciter to view 10 Recitation fields
4. Click on media link to get proper recitation file