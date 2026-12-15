```bash
grep [options] 'pattern' files
```

- `-i`: without caring about uppercase or lowercase
```bash
grep -i 'error' app.log
>> 7: ERROR connection timeout
>> 18: Error failed to fe
```

- `-n`: show line number with matching line
```bash
grep -n 'timeout' app.log
>> 7: Error connection timeout
>> 42: request timeout after 30s
```

- `-w`/`-x`: matching word / whole line exactly
```bash
grep -w 'port' app.conf
>> port = 8080
>> api.port = 9000

grep -x 'DONE' tasks.txt
>> DONE
```

- `-v`: show line that do **not** match pattern
```bash
grep -v 'DEBUG' app.long
>> INFO Server started
>> INFO Listening on port 8080
```

- `-E` : Used regular expression (`|, +, ?, (), ..`)
```bash
grep -E 'ERROR|WARN' app.log
>> WARN low disk space
>> ERROR failed to write file 
>> WARN retrying in 5s
```
- `-r` : search recursively, find matching(`TODO`) and all its subfolder
```bash
grep -r 'TODO' src/
>> src/main.go:12:// TODO: add validation
>> src/api/handler.go.48: // TODO handle error
```
- `-l` : show only file name
```bash
grep -rl "ERROR" logs/
logs/app.log
logs/worker.log
```
