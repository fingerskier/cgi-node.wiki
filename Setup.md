#Setup

If you can follow simple instruction then YES.

The simplified version:
- Download the appropriate Node.js binary from here and copy it to your bin folder on your site.
- Download `cgi-node.js` from here and copy it to your `cgi-bin` folder on your site.
- Update the first line within `cgi-node.js` to point to the location of the node executable you uploaded earlier.
- Ensure you have `.htaccess` file that contains the following information:
```
Action cgi-node /cgi-bin/cgi-node.js 
AddHandler cgi-node .jss
```