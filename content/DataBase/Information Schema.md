
#### 查詢有哪些 table
```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public';
```

##### 查詢對應 table column
```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_name = '<table name>' 
AND table_schema = 'public';
```

#### 所有 tables 的 columns
```sql
SELECT table_name, column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'public'
```