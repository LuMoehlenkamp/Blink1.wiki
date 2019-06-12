Current ToDos:

* mqtt wrapper implementation without using threads
 a) reconnect if constructor fails to connect to the broker

* implementation of meter message interpreter
 a) identify beginning of new message
 b) split message into individual lines
 c) parse OBIS codes and corresponging values including their units

* inject new message into database
