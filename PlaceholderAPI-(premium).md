# In ServerSelectorX
You can use any PlaceholderAPI placeholder in basically any string in ServerSelectorX, such as item names and lores. If you would like to use placeholders anywhere it is not currently possible, please [open an issue](https://github.com/ServerSelectorX/ServerSelectorX/issues/new).

# In other plugins
ServerSelectorX registers all ServerSelectorX server placeholders as PlaceholderAPI placeholders. Use them in this format:
```
%serverselectorx_server_<servername>_<placeholdername>%
```
For example `%serverselectorx_server_creative_status%` or `%serverselectorx_server_smp_whitelist%`