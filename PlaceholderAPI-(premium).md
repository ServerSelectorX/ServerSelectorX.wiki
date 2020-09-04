# In ServerSelectorX
You can use any PlaceholderAPI placeholder in basically any string in ServerSelectorX, such as item names and lores. If you would like to use placeholders where it is not currently possible, please [open an issue](https://github.com/ServerSelectorX/ServerSelectorX/issues/new).

If a placeholder is not working, first check if it's really an SSX issue by trying to parse it using `/papi parse`. Make sure the proper expansions are installed.

## Sending PlaceholderAPI placeholders from other servers to SSX
- Install SSX-Connector on the other server if you haven't already done so
- [Install the PlaceholderAPI addon](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Installing-SSX-Connector#installing-addons-for-more-placeholders)
- Configure the PlaceholderAPI addon to send the placeholders you want
- Use those placeholders like regular SSX placeholders in the menu (using {}, not %%)

# In other plugins
Do **not** use `/papi ecloud download ServerSelectorX`! This expansion was not made by me and it only supports older versions of ServerSelectorX. You don't need to download anything to be able to use SSX with PAPI.

You can use any ServerSelectorX server placeholder in other plugins that support PlaceholderAPI:
```
%ssx_server_<servername>_<placeholdername>%
```
In versions older than 2.1.0, use `serverselectorx` instead of `ssx`.

To get the server status use `status`. The online/offline text is configurable in misc.yml

Examples:
- {whitelist} placeholder from smp: `%serverselectorx_server_smp_whitelist%`
- creative server status: `%serverselectorx_server_creative_status%`

# Displaying total online count of multiple servers
Using the [Math](https://api.extendedclip.com/expansions/math/) PlaceholderAPI expansion, you can display the sum of multiple placeholders. Use the PlaceholderAPI placeholders as described above. For example, to display the  total online count of `server1` and `server2`:
```
%math_{ssx_server_server1_online}+{ssx_server_server2_online}[precision:0]%
```
In `misc.yml`, change `placeholders.offline` from `-` to `0` so the placeholder works even when a server is offline