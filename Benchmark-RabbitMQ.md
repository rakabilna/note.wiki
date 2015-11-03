## RABBITMQ TEST

####35.000 Messages | 8 Consumers

-rw-rw-r-- 1 imaderakateja imaderakateja 11414 Nov  3 17:35 myfile_0.txt

-rw-rw-r-- 1 imaderakateja imaderakateja 11414 Nov  3 17:36 myfile_34999.txt

####35.000 Messages | 1 Consumer

-rw-rw-r-- 1 imaderakateja imaderakateja 11414 Nov  3 18:33 myfile_0.txt

-rw-rw-r-- 1 imaderakateja imaderakateja 11414 Nov  3 18:34 myfile_34999.txt


## RABBITMQ BENCHMARK

10.000 Messages

Job: Write files based on message

Used supervisord for watching messages

### TEST #1

1 Producer | 2 Consumers

Time Start : 06:38:07am | Time Finished : 06:49:00am => 11 minutes

### TEST #2

1 Producer | 5 Consumers

Time Start :06:54:14am  | Time Finished : 07:05:27am => 11 minutes

### TEST #3

1 Producer | 10 Consumers

Time Start :07:09:53am  | Time Finished : 07:21:15am => 11 minutes


### TEST #3A
1 Producer | 8 Consumers

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 14:50 myfile_0.txt

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 15:01 myfile_9999.txt

### TEST #3B
1 Producer | 4 Consumers

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 15:06 myfile_0.txt

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 15:18 myfile_9999.txt


### WITH SLEEP 1 second
#### 1 Producer | 4 Consumer

1000 Messages

Sleep 1 second. => 1 process pasti 1 1s

Run publisher and consumer at the same time

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 16:01 myfile_0.txt

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 16:05 myfile_999.txt

Run publisher and consumer at different time

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 16:16 myfile_0.txt

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 16:20 myfile_999.txt

#### 1 Producer | 8 Consumer

1000 Messages

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 16:24 myfile_0.txt

-rw-rw-r-- 1 imaderakateja imaderakateja 4 Nov  3 16:26 myfile_999.txt