# SurajMod Admin Panel

SurajMod Admin Panel is a simple and advanced dashboard for managing keys, users, and settings.

## 🚀 Features
- Add, edit and delete keys  
- Lifetime / Expired / Warning system  
- HWID lock support  
- Modern UI with themes  
- JSON-based key storage  
- Mobile-friendly design  

## 📂 Files
- **index.html** → Main admin panel  
- **key.json** → Stores all keys  
- **.gitlab-ci.yml** → CI/CD pipeline  
- **README.md** → Project info  

## 🔧 How to Use
1. Open the admin panel (`index.html`)  
2. Add or edit keys  
3. Save keys to `key.json`  
4. Upload to your server or host  

## 📁 key.json Example
```json
{
  "keys": [
    {
      "id": "1",
      "key": "SURAJ-123-KEY",
      "owner": "admin",
      "expires_at": "lifetime",
      "status": "valid"
    }
  ]
}
