Current ToDos:

* mqtt wrapper implementation without using threads
 - reconnect if constructor fails to connect to the broker

* implementation of meter message interpreter
 - identify beginning of new message
 - split message into individual lines
 - parse OBIS codes and corresponging values including their units

* inject new message into database
