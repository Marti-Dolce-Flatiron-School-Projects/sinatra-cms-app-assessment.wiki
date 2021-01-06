# USING CORNEAL TO BUILD A SINATRA APP

```
gem install corneal

corneal new App-Name

cd App-Name

bundle install

shotgun (starts the server)

You can generate a model and migration file: corneal model NAME
```

## Adding ActiveRecord for storing information in a database

```
Try{
corneal model/scaffold Movie movie:string URL:string movieType:string rating:integer minutes:integer year:string genres:string votes:integer released:date directors:string
}


```