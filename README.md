# 🐳 Docker Storage Lab

In this lab, I learned how Docker stores container and image data on the host, how to map volumes for persistence, and how to recover data after container crashes using host-mapped storage.

---

## 📋 Lab Overview

**Goal:**

* Identify where Docker stores its internal files
* Inspect container storage directories
* Run MySQL with and without persistent storage
* Demonstrate data loss when no volume is used
* Use Docker volumes to persist MySQL data
* Recover data after container crashes

**Learning Outcomes:**

* Locate Docker’s internal storage at `/var/lib/docker`
* Identify container directories by container ID
* Use `-v HOST:CONTAINER` to persist data
* Understand MySQL’s data directory (`/var/lib/mysql`)
* Restore databases automatically by reusing persistent host folders

---

## 🛠 Step-by-Step Journey

### **Step 1: Find Docker’s Storage Location**

Docker stores all container and image data under:

```
/var/lib/docker
```

✔️ Confirmed as the root storage directory.

---

### **Step 2: Identify Directory Containing Files for Alpine-3 Container**

Checked all container directories:

```bash
ls /var/lib/docker/containers
```

Found directory:

```
6eb...
```

✔️ This folder contains metadata and logs for the Alpine-3 container.

---

### **Step 3: Run a MySQL Container (No Volume Attached)**

**Command:**

```bash
docker run -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=DB_PASS123 \
  mysql
```

✔️ MySQL container created
✔️ Data now stored *inside* the container (not persistent)

---

### **Step 4: Insert Data and Verify It**

A script `get-data.sh` was provided to query data:

```bash
sh get-data.sh
```

Output shows:

✔️ **30 customers** inserted (each with ID, name, phone, email)

---

### **Step 5: Simulate Database Crash**

The container was removed.

Trying to read data again:

```
Error: No such container
```

❌ Data is lost because MySQL storage was not persisted
❌ `/var/lib/mysql` was inside the destroyed container

---

### **Step 6: Rerun MySQL With Persistent Storage**

This time, map a volume:

* Host path: `/opt/data`
* Container MySQL data path: `/var/lib/mysql`

**Command:**

```bash
docker run -v /opt/data:/var/lib/mysql \
  -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=DB_PASS123 \
  mysql
```

✔️ Data now persists in `/opt/data` on the host
✔️ Container crashes will no longer destroy MySQL data

---

### **Step 7: Reinsert Data and Verify Again**

```bash
sh get-data.sh
```

✔️ Data successfully stored
✔️ Visible via the script

---

### **Step 8: Database Crashes Again — But Data Survives**

Re-run MySQL using the *same* volume:

```bash
docker run -v /opt/data:/var/lib/mysql \
  -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=DB_PASS123 \
  mysql
```

Then check:

```bash
sh get-data.sh
```

✔️ Data is STILL present
✔️ Persistence works correctly
✔️ End of lab

---

## ✅ Key Commands Summary

| Task                       | Command / Notes                                                         |
| -------------------------- | ----------------------------------------------------------------------- |
| Docker storage location    | `/var/lib/docker`                                                       |
| List container directories | `ls /var/lib/docker/containers`                                         |
| Run MySQL (no volume)      | `docker run -d --name mysql-db -e MYSQL_ROOT_PASSWORD=DB_PASS123 mysql` |
| Run MySQL with volume      | `docker run -v /opt/data:/var/lib/mysql ...`                            |
| Check inserted data        | `sh get-data.sh`                                                        |
| Verify persistence         | Run MySQL again with the same volume                                    |

---

## 💡 Notes / Tips

* `/var/lib/docker` contains **all** Docker-managed data (images, layers, containers).
* Container directories under `/var/lib/docker/containers` match the **container IDs**.
* Mapping volumes is critical for databases — otherwise data is lost when containers are deleted.
* MySQL stores its data in `/var/lib/mysql` inside the container.
* Mapping this folder to the host ensures full persistence and easy recovery.

---

## 📌 Lab Summary

| Step                       | Status | Key Takeaways                                 |
| -------------------------- | ------ | --------------------------------------------- |
| Identify Docker storage    | ✅      | `/var/lib/docker`                             |
| Find container directory   | ✅      | Directory starting with `6eb`                 |
| Run MySQL (no volume)      | ✅      | Data stored inside container → not persistent |
| Insert data (30 customers) | ✅      | Verified with script                          |
| Simulate crash             | ❌      | Data lost                                     |
| Rerun MySQL with volume    | ✅      | Data stored in `/opt/data`                    |
| Crash again + recover      | ✅      | Data persists and restored                    |

---

## ✅ References

* [Docker Storage Overview](https://docs.docker.com/storage/)
* [Bind Mounts vs Volumes](https://docs.docker.com/storage/bind-mounts/)
* [MySQL Docker Image](https://hub.docker.com/_/mysql)
* [Understanding `/var/lib/docker`](https://docs.docker.com/engine/reference/commandline/dockerd/)
