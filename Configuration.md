# Configuration

## RainbowRestWebFilter
If you want to override default names of params for fields filtering and inclusion, you could  provide new names via init-params in web.xml
```
<filter>
    <filter-name>RainbowRestWebFilter</filter-name>
    <filter-class>ua.net.tokar.json.rainbowrest.RainbowRestWebFilter</filter-class>
    <init-param>
        <param-name>fields</param-name>
        <param-value>myFieldsName</param-value>
    </init-param>
    <init-param>
        <param-name>include</param-name>
        <param-value>exposeFieldName</param-value>
    </init-param>
</filter>
```
After this your URLs will look like:
```
/groups?myFieldsName=id,title
```
```
/groups?exposeFieldName=users
```


## RainbowRestBatchFilter