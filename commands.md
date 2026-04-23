# Directus DB Sync (Main → Backup)

## 1. Stop backup Directus

```bash
docker stop directus_backup
```

---

## 2. Create dump from main DB

```bash
docker exec -it postgres_main sh -c "pg_dump -U directus -d directus_main -Fc -f /tmp/main.dump"
```

---

## 3. Verify dump exists

```bash
docker exec -it postgres_main sh -c "ls -lh /tmp/main.dump"
```

---

## 4. Copy dump to local machine

```bash
docker cp postgres_main:/tmp/main.dump ./main.dump
```

---

## 5. Reset backup DB

```bash
docker exec -it postgres_backup psql -U directus -d directus_backup -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
```

---

## 6. Copy dump into backup container

```bash
docker cp ./main.dump postgres_backup:/tmp/main.dump
```

---

## 7. Restore dump into backup DB

```bash
docker exec -it postgres_backup sh -c "pg_restore -U directus -d directus_backup /tmp/main.dump"
```

---

## 8. Verify restore worked

```bash
docker exec -it postgres_backup psql -U directus -d directus_backup -c "\dt"
```

---

## 9. Start backup Directus

```bash
docker start directus_backup
```

---

## 10. Copy uploaded files (if needed)

```bash
cp -r uploads-main/. uploads-backup/
```

---

## 11. Restart backup Directus

```bash
docker restart directus_backup
```
