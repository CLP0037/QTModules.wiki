




###  二进制文件读取  ###

文件打开方式
![fileopen_Mode](images/fileopen_Mode.png)

注意：读取二进制文件时打开方式不能选择QIODevice::Text，否则0x0D无法正常读取，因为读取时它会被认为是换行符

