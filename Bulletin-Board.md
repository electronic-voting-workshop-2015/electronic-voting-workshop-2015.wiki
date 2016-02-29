# The Bulletin Board

The Bulletin Board is a web-app written in Ruby using a framework called Sinatra.
We use MySQL as our database, which is located on the same machine as the web-app.

## Setting up the Bulletin Board

First go to the `bulletinboard` directory. 
You need a working Ruby installation. New linux distributions have one already installed.
You also need to install the MySQL development files. In Ubuntu this means

```
$ sudo apt-get install libmysqlclient-dev
```

Then

```
$ sudo gen install bundle
```

and after that

```
$ bundle install
```

This will install all the ruby libraries we need.


## Creating the Database
For the web-app to work, it needs a database. Install mysql server:

```
$ sudo apt-get install mysql-server
```

then 

```
$ rake setup_mysql_first_time
```

to setup permissions.

To create the database properly

```
$ rake db:create
$ rake db:setup
```

Do this again for the TEST environment:
```
$ RACK_ENV=test rake db:create
$ RACK_ENV=test rake db:setup
```

## Running tests

To make sure everything is OK

```
$ rake test
```

This will run our unit tests.

## Running the Web App
like so

```
$ rake run
```

this will launch a webserver listening on port 4567


# Sending some POST and GET requests using Wget

Here's a small example of publishing commits and then retrieving the data:

```
$ wget -q --header "Content-Type: application/json" --post-data='{"content":{"party_id":5,"t":7,"[b]-1[\b]commitment":[56,88]}}'  -O- http://localhost:4567/publishCommitment

$ wget -q --header "Content-Type: application/json" --post-data='{"content":{"party_id":8,"t":17,"commitment":[40,90]}}'  -O- http://localhost:4567/publishCommitment

$ wget -q  -O- http://localhost:4567/retrieveCommitment
[{"party_id":5,"t":7,"commitment":[56,88]},{"party_id":8,"t":17,"commitment":[40,90]}]
```

# Sending and retrieving votes

Example of posting votes to the BB:

```
To send 3 votes "123456", "538495", "4562" (3 races) from ballot_box 10 and serialNumner 23456, do this:

$ wget -q --header "Content-Type: application/json" --post-data='{"ballot_box": 10, "SerialNumber": 23456, "votes": [ {"vote_value": "123456"}, {"vote_value": "538495"}, {"vote_value": "4562"}], "signature": "ekjfkjansfads"}'  -O- http://localhost:4567/sendVote
```

Example of retrieving the votes:
```
To get ALL votes in the BB, perform: 
$ wget -q  -O- http://localhost:4567/getBBVotes/-1

Response:
[{"vote_id":1,"vote_value":"123456","ballot_box":10,"serial_number":23456,"race_id":1},{"vote_id":2,"vote_value":"538495","ballot_box":10,"serial_number":23456,"race_id":2},{"vote_id":3,"vote_value":"4562","ballot_box":10,"serial_number":23456,"race_id":3}]

To get votes from a specific race (for example race_id 2), perform: 
$ wget -q  -O- http://localhost:4567/getBBVotes/2

Response:
[{"vote_id":2,"vote_value":"538495","ballot_box":4,"serial_number":23456,"race_id":2}]
```
