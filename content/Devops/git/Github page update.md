```bash
Obsidian Vault $> pwd
/Users/jason0103/Documents/Obsidian Vault
```

```bash
cd ~/quartz
rm -rf content
mkdir content
cp -R "/Users/jason0103/Documents/Obsidian Vault/"* content/
```

```bash
git add .
git commit -m "resync"
git push
```

