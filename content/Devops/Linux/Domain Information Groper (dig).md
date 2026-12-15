
```bash
dig [DNS server] [domain] [紀錄類型] [option]
```
常見用法：ex. example.com
- 基本查詢
```bash
dig example.com
```
- 指定紀錄類型（MX、NS、TXT、AAAA、CNAME、SOA）
```bash
dig example.com MX
dig example.com TXT
```
- 指定特定 DNS 
```bash
dig @1.1.1.1 example.com A
```
- 精簡輸出
```bash
dig example.com +short
dig example.com +noall +answer
```
- 反向解析：用IP查Domain
```bash
dig -x 8.8.8.8 +short
```
