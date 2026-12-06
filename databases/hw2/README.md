# HW2


## Настройка бд

```sh
curl -fL https://atlas-education.s3.amazonaws.com/sampledata.archive \
  -o sampledata.archive  
```

```sh
mongorestore \                                                        
  --uri="mongodb://localhost:54323" \
  --archive=sampledata.archive \
  --nsInclude="sample_mflix.*"
```