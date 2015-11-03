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