Merge files:
```bash
find . -name "file*.txt" | xargs cat > ./merged.txt
```

Find content on path recursively:
```bash
grep -rnw '/opt/mypath/' -e 'error' -i
```
scp a file
```
scp -i key.pem az-user@10.0.0.0:/home/user/from.txt \
     /Users/user/Documents/to.txt
```
scp multiple files
```bash
scp -i key.pem user@10.0.0.0:/opt/mypath/"file*.txt" <destination>
```

Loop over str values
```bash
for VARIABLE in var1 var2 var3
do
    echo ${VARIABLE}
    ...
    echo "-----"
done
```
find running java process and kill
```
pgrep java
pkill java
```