## Useful SQL Queries for Persisted-Logs

## Get the last 10 logs

`select * from app_log order by id desc limit 10;`

## Get the last id

`select max(id), max(id)-351148 from app_log;`

## Delete all logs after a certain id

`delete from app_log where id > 351148;`