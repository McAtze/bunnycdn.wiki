For the sake of simplicity, we will assume your site name and its url. Moving forward we will use this site as example to do CRUD operation. 

Just use the below code to add a new website to BunnyCDN network.
```php
$zone_name = 'MyBunnyCDNSite';
$zone_url = 'https://mybunnycdnsite.com';

$d1 = $cdn->Account($account_key)->CreateNewZone($zone_name, $zone_url);
```

After the process is done, it will return array which will have an array object of status and others. 

If the status is "error", you want to look at the "msg" array object to find out more details.

Example of an error message:
```json
{
   "status": "error",
   "http_code": 400,
   "msg": {
      "ErrorKey": "pullzone.name_taken",
      "Field": "Name",
      "Message": "The pull zone name is already taken."
   }
}
```

Success message would look like this:
```json
{
   "status": "success",
   "zone_id": 35617,
   "zone_name": "MyBunnyCDNSite",
   "origin_url": "http://mybunnycdnsite.com",
   "cdn_url": "MyBunnyCDNSite.b-cdn.net",
   "zone_details": {
      "Id": 35617,
      "Name": "MyBunnyCDNSite",
      "OriginUrl": "http://mybunnycdnsite.com",
      "Enabled": true,
      "Hostnames": [
         {
            "Id": 46505,
            "Value": "MyBunnyCDNSite.b-cdn.net",
            "ForceSSL": false,
            "IsSystemHostname": true,
            "HasCertificate": true
         }
      ],
      "StorageZoneId": 0,
      "AllowedReferrers": [],
      "BlockedIps": [],
      "EnableGeoZoneUS": true,
      "EnableGeoZoneEU": true,
      "EnableGeoZoneASIA": true,
      "EnableGeoZoneSA": true,
      "EnableGeoZoneAF": true,
      "ZoneSecurityEnabled": false,
      "ZoneSecurityKey": "b69c3be0-4fa3-47dd-8a9f-d335400a47f9",
      "ZoneSecurityIncludeHashRemoteIP": false,
      "IgnoreQueryStrings": true,
      "MonthlyBandwidthLimit": 0,
      "MonthlyBandwidthUsed": 0,
      "AddHostHeader": false,
      "Type": 0,
      "CustomNginxConfig": "",
      "AccessControlOriginHeaderExtensions": [
         "eot",
         "ttf",
         "woff",
         "woff2",
         "css"
      ],
      "EnableAccessControlOriginHeader": true,
      "DisableCookies": true,
      "BudgetRedirectedCountries": [],
      "BlockedCountries": [],
      "DisableDualCache": false,
      "CacheControlMaxAgeOverride": -1,
      "BurstSize": 0,
      "RequestLimit": 0,
      "Disabled": false,
      "BlockRootPathAccess": false,
      "CacheQuality": 75,
      "LimitRatePerSecond": 0,
      "LimitRateAfter": 0,
      "ConnectionLimitPerIPCount": 0,
      "PriceOverride": 0,
      "AddCanonicalHeader": false,
      "EnableLogging": true,
      "IgnoreVaryHeader": true,
      "EnableCacheSlice": false,
      "EdgeRules": []
   }
}
```

> **Note**
> The 'zone_id' is the most important part. You want to save that in your database somewhere as you will need it to do other CRUD operations.