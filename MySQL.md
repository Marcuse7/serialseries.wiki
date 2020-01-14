# MySQL

## Google Cloud  

<img src="https://cloud.google.com/_static/e0c37e1e84/images/cloud/cloud-logo.svg?hl=de" alt="Google Cloud logo" height="36">


### Unencrypted, from command line
Use 
```
mysql --host=35.246.239.48 --user=root --password=e8RnK7WIjcSf5Y78By2XWP0YuB serialseries
```
from training room. 

If you want access from home:
1. Determine your IP address on page https://www.whatismyip.com/de/ .
2. Add your IP address on page https://console.cloud.google.com/sql/instances/serialseriesdb/connections?hl=de&project=wildcodeschool . (You can also determine the IP address _range_ your provider uses on page https://myip.ms/info/whois/ and enter the "owner CIDR" for your IP address instead.)

### Encrypted, from command line
You need three SSL-related files. From the folder with these files, use
```
mysql --ssl-ca=server-ca.pem --ssl-cert=client-cert.pem --ssl-key=client-key.pem --host=35.246.239.48 --user=root --password=e8RnK7WIjcSf5Y78By2XWP0YuB serialseries
```
to connect MySQL.
