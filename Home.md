## **What is ClientStorageJS ?**
It has a common and separate set,get and remove method to use client storage such as cookie,local and session storage.

### **List of functions with example**
## Compability functions
1. CLS.isCookieSupported() - checks is cookie supported or enabled
1. CLS.isLocalStorageSupported() - checks is local storage supported
1. CLS.isSessionStorageSupported() - checks is session storage supported

## Get instance functions 
1. CLS.getCookieInstance() - gets cookie instance
1. CLS.getLocalStorageInstance() - gets local storage instance
1. CLS.getSessionStorageInstance() - gets session storage instance 
1. CLS.getInstance(CLS.TYPE.LOCAL) - gets instance by type

## Cookie
1. CLS.setInCookie("username","test",2*24*60*60*1000); - sets username in cookie with expiry 2 days
1. CLS.getFromCookie("username"); - gets username from cookie
1. CLS.removeFromCookie("username") - removes username from cookie
### **Short hand code**
`var obj = CLS.getInstance(CLS.TYPE.COOKIE); `   
`obj.set("username","test2",2*24*60*60*100); `  
`obj.get("username");  `  
`obj.remove("username");   ` 

## Local Storage
1. CLS.setInLocalStorage("username","test"); - sets username in local storage
1. CLS.getFromLocalStorage("username"); - gets username from local storage
1. CLS.removeFromLocalStorage("username") - removes username from local storage
### **Short hand code**
`var obj = CLS.getInstance(CLS.TYPE.LOCAL); `   
`obj.set("username","test2"); `  
`obj.get("username");  `  
`obj.remove("username");   `  

## Session Storage
1. CLS.setInSessionStorage("username","test"); - sets username in session storage
1. CLS.getFromSessionStorage("username"); - gets username from session storage
1. CLS.removeFromSessionStorage("username") - removes username from session storage
### **Short hand code**
`var obj = CLS.getInstance(CLS.TYPE.SESSION); `   
`obj.set("username","test2"); `  
`obj.get("username");  `  
`obj.remove("username");   `  

 `




 

