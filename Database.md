#Setting Up The Database
The postgresql database is currently hosted on the cloud server. We attempted to make it accessible from different clients but that proved beyond difficult. Therefore any code requiring access to the database must run on the server.

#Connecting To The Database
SQLAlchemy requires setting a configuration option with an appropriate connection string:
>SQLALCHEMY_DATABASE_URI = 'postgresql+psycopg2://<username>:<password>@localhost:5432/<database_name>'  
username: The database username  
password: The password for the user specified. We had to add the PASSWORD role option to the user for this to function  
database_name: name of the database to which we need to connect  