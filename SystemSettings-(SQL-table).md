The following settings are available to configure the system behavior

| Key  | Description |
| ------------- | ------------- |
| DateTimeFormat | format for date time as used in the system. Default is yyyy-MM-dd HH:mm:ss.fff |
| DateTimeFormatFrontEnd | format for data time as used in the apps. Default is yyyy-MM-dd HH:mm:ss.fff |
| TenantId | TenantId as unique string for tenant. Prefered is a guid. Default is "local" |
| TenantDomain | Domain used for tenant, ie url http://customerX.konstrukt.net would be tenant domain "customerX" v
| DisableCheckUserCalcsAfterShareData | Defines wheather or not to disable running user calculations on other user that the one publising or not. Default value is true |
| DimValueCacheTimeoutMin | timeout in minutes to cache dim values. Default is 1440 |
| DimTagCacheTimeoutMin | timeout in minutes to cache dim tags. Default is 1440 |
| DimTaggingCacheTimeoutMin | timeout in minutes to cache dimtagging items. Default is 1440 |
| WorkQueueExecutionDelayInSeconds | How long to wait until firing away user calculations when editing data in grid. If ther has been no activity after this many seconds to calculation will trigger. |
| ApplyDialog| true/false. Sets wheather to show a dialogue asking if user wants to apply changes when leaving the app |