# Connect Server To Database

- [ ] Navigate to “Database Deployments”
- [ ] Click “Connect”
- [ ] Click “Connect Your Application”
- [ ] Select “C# / .NET” for the driver
- [ ] Select “2.13 or later” for the version
- [ ] Copy the connection string
- [ ] Add the connection string to `Secrets.json`

```json
// Secrets.json

{
  "ConnectionStrings": {
    "CommBank": "mongodb+srv://boopathibunny133_db_user:bunny133@cluster0.cigc1yf.mongodb.net/"
  }
}
```
