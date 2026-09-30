# Relations
![db relations](https://user-images.githubusercontent.com/2534400/192278723-be61c98d-a2be-454d-aa42-f63c780c6b29.png)

# Useful tricks
## Get INSERT sql from existing row
```shell
pg_dump -h host -U user -d dbname --table=your_table --data-only --column-inserts --where="id=123"
```

# Helpful info
* [Schema.org](https://schema.org)
* [PG Tools without PG DB](https://dba.stackexchange.com/questions/193023/pg-dump-without-postgresql)