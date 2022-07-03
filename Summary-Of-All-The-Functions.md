## Create New Zone
```php
$d1 = $cdn->Account($account_key)->CreateNewZone($zone_name , $zone_url );
```

## Get Zone
```php
$zoneid = 35649; //35617
$d1 = $cdn->Account($account_key)->GetZone($zoneid);
```

## Get Zone List
```php
$d1 = $cdn->Account($account_key)->GetZoneList();
```

## Get Zone Log
```php
$zoneid = 35649; //35617
$d1 = $cdn->Account($account_key)->Logs($zoneid);
```

## Purge URL
```php
$purge_url = 'http://MyBunnyCDNSite.b-cdn.net/awesome-functions.min.js';
$d1 = $cdn->Account($account_key)->PurgeURL($purge_url);
```

## Purge Zone Cache
```php
$d1 = $cdn->Account($account_key)->PurgeZoneCache($zoneid);
```

## Add Host Name
```php
$host_name_url = 'cdn.mybunnycdnsite.com';
$d1 = $cdn->Account($account_key)->AddHostName($zoneid,$host_name_url);
```

## Delete Host Name
```php
$host_name_url = 'cdn.mybunnycdnsite.com';
$d1 = $cdn->Account($account_key)->DeleteHostName($zoneid,$host_name_url);
```

## Add Blocked IP
```php
$blocked_ip = '153.208.102.234';
$d1 = $cdn->Account($account_key)->AddBlockedIP($zoneid,$blocked_ip);
```

## Remove Blocked IP
```php
$blocked_ip = '153.208.102.234';
$d1 = $cdn->Account($account_key)->RemoveBlockedIP($zoneid,$blocked_ip);
```

## Stats
```php
$d1 = $cdn->Account($account_key)->Stats();
```

## Billing
```php
$d1 = $cdn->Account($account_key)->Billing();
```

## Apply Code
```php
$promo_code = 'mycode';
$d1 = $cdn->Account($account_key)->ApplyCode($promo_code);
```

## Delete Zone
```php
$d1 = $cdn->Account($account_key)->DeleteZone($zoneid);
```

## Put File 
```php
$d1 = $cdn->Storage($storage_key)->PutFile($local_upload_file_path, $storage_zone_path, $storage_zone_file_path);
```

## Get Storage Zone
```php
$d1 = $cdn->Storage($storage_key)->GetStorageZone($storage_path);
```

## Delete File
```php
$d1 = $cdn->Storage($storage_key)->DeleteFile($storage_path);
```