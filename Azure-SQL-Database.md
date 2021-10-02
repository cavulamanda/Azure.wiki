# Enabling Firewall to connect
Sometimes the connection to Azure SQL database doesn't work, please do check if the IP is added to the firewall. This can be location the SQL Server Firewall settings.


# Managing Timezone
In azure it is possible that the Timestamp is in UTC and end client may want it in local timezone. Use the below SQL:
```sql
SELECT * FROM sys.time_zone_info --WHERE current_utc_offset = N'+01:00'
SELECT CAST(SYSDATETIMEOFFSET() AT TIME ZONE 'GMT Standard Time' AS DATETIME)
```