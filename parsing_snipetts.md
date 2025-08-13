## 1. Поддомены в CSV в формате subdomain, ip
```bash
for i in $(cat subdomains.txt); do echo $i,$(nslookup $i | grep -A 1 Name: | grep Address: | cut -f 2 -d ' '); done
```

## 2. Вывод обнаруженных портов в отдельные файлы, названные поддоменом, где они были обнаружены
```bash
mkdir results && cd results && for i in $(cat ../output.txt | grep '\[OPEN_TCP_PORT\]' | cut -f 2); do echo $i | cut -f 2 -d ':' >> $(echo $i | cut -f 1 -d ':'); done
```

## 3. Вывод обнаруженных портов в CSV формата subdomain, port
```bash
for i in $(cat output.txt | grep '\[OPEN_TCP_PORT\]' | cut -f 2); do echo $(echo $(echo $i | cut -f 1 -d ':'),$(echo $i | cut -f 2 -d ':')); done | sort -u -k 1
```

## 4. Вывод данных для импорта, формат subdomain:port1,port2. Использовать с п. 2
```bash
for i in $(ls); do echo $i:$(for j in $(cat $i); do echo $j,;done |sort -u -k 1 -t' ' -n | sed '$ s/.$//');done > ../rte
```