Welcome to the CelebV-HQ wiki!
## 1 data distributed by emotion
1.1 sql query sentense
```
SELECT count(*), emotion 
FROM sys.emotion_table
# WHERE (end_sec-start_sec) > 5.0
GROUP BY emotion
```
result:
```
# count(*), emotion
203, disgust
362, contempt
426, fear
568, surprise
1949, anger
2324, sadness
5998, happy
26076, neutral
```

1.2 duration > 5 seconds
sql
```
SELECT count(*), emotion 
FROM sys.emotion_table
WHERE (end_sec-start_sec) > 5.0
GROUP BY emotion
```
Result:
```
# count(*), emotion
10497, neutral
2143, happy
117, fear
126, surprise
660, anger
996, sadness
89, contempt
44, disgust
```

1.3 duration > 8 seconds
```
SELECT count(*), emotion 
FROM sys.emotion_table
WHERE (end_sec-start_sec) > 8.0
GROUP BY emotion
```
Result:
```
# count(*), emotion
5225, neutral
1099, happy
242, anger
475, sadness
55, surprise
35, contempt
31, fear
20, disgust
```
1.4 duration > 10 seconds
```
SELECT count(*), emotion 
FROM sys.emotion_table
WHERE (end_sec-start_sec) > 10.0
GROUP BY emotion
```
Result:
```
# count(*), emotion
3890, neutral
808, happy
151, anger
304, sadness
21, contempt
18, fear
11, disgust
36, surprise
```
