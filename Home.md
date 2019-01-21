**litdb**  
_firefox sqlite via commandline_  
***


**installation**:  
required packages  
```
sudo apt-get install python-bs4 python-lxml
```

download .deb file then   
```  
sudo dpkg -i litdb_x_x_y.deb  
```
**workflows**:  

**backup bookmarks**  
```
litdb  
```  
**import bookmarks from .htm**  
```
litdb -i bkm.htm  
```
**reload most recent backup**  
```
litdb -r  
```
**shuffle bookmarks in place**   
```
litdb -sh  
```
**sort bookmarks in place alphabetically**  
```
litdb -z  
```
**output bookmarks for processing**  
```
litdb -o | xargs command  
```
**soft reset (links only)**  
```
litdb -sr  
```

**hard reset (everything)**  
```
litdb -d  
```
**create blank htm**  
```
litdb -g  
```