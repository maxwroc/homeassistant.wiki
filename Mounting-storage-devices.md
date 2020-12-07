### Listing available devices

```
sudo blkid
```
![image](https://user-images.githubusercontent.com/8268674/101297209-b95db580-381f-11eb-8fa5-e9f2e866c4f3.png)

### Mounting drives at the boot time

```
sudo vi /etc/fstab
```

For the above `blkid` listing I have added two entries
```
UUID=02d7b398-432f-45f7-b2f5-84038022efc9 /mnt/stuff ext3 defaults,auto,users,rw,nofail 0 0
UUID=54595d28-2f38-45b5-848c-55516c4ba6bc /mnt/media ext3 defaults,auto,users,rw,nofail 0 0
```
So the final result looks like the following

![image](https://user-images.githubusercontent.com/8268674/101297243-f75ad980-381f-11eb-804c-4489e63f9bc4.png)