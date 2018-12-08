* [A. Home](https://github.com/jetxeberria/hello-world/wiki/)    
* [B. Global Index](https://github.com/jetxeberria/hello-world/wiki/global-index)  
---
#### Index
* [1. Memory](https://github.com/jetxeberria/hello-world/wiki/Memory#1-memory)  
  * [1.1 Monitor memory usage](https://github.com/jetxeberria/hello-world/wiki/Memory#11-monitor-memory-usage)  
  * [1.2 Clean APT Cache](https://github.com/jetxeberria/hello-world/wiki/Memory#12-clean-apt-cache)  
  * [1.3 Remove old kernel](https://github.com/jetxeberria/hello-world/wiki/Memory#13-remove-old-kernel)  
  * [1.4 Remove packages and dependencies no longer required](https://github.com/jetxeberria/hello-world/wiki/Memory#14-remove-packages-and-dependencies-no-longer-required)  

---

# Napar Lan-sare

## 1. Memory

### 1.1 Monitor Memory Usage
 
With GNOME application
```
gnome-system-monitor
```
With watch & free command
```
watch -n 5 free -h
```

### 1.2 Clean APT Cache

Know how big apt-cache is:
```
sudo du -sh /var/cache/apt/archives
```
Clean it:
```
sudo apt-get clean
```

### 1.3 Remove old kernel 

```
sudo apt-get autoremove --purge
```

### 1.4 Remove packages and dependencies no longer required
```
sudo apt-get autoremove
```
