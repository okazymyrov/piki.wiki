### Mac
```bash
base64 -b 64 /dev/random  | head
echo "$(date +%s):$(base64 -b 64 /dev/random | head) " | shasum -a 512 | base64 -b 64
```

### Linux
```bash
base64 -b 64 /dev/random  | head
```