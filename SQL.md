###SQL Server
* [Sql Server Overview](http://timoday.edu.vn/category/khoa-hoc/sql/)

### Issues
* [http://hsqldb.org/doc/guide/sessions-chapt.html](Sessions and Transactions)

### PgSQL
* [Using regexps in PostgreSQL](http://blog.lerner.co.il/regexps-in-postgresql/)
#### Note
* Fix auto increase id duplicate : SELECT setval('collection_records_id_seq', (SELECT MAX(id) FROM collection_records)+1);
* [Transaction trong SQL](http://vietjack.com/sql/transaction_trong_sql.jsp)
### Phpmyadmin 
* Restore large DB: upload on backup folder on vps => mysql => source <path backup.sql>