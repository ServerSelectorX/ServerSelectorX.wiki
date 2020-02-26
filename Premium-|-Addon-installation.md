This is for connector 1.x only, probably outdated. [Go here](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Installing-SSX-Connector#installing-addons-for-more-placeholders) instead!

Addons for SSX-Connector add more placeholders. You can download a zip of all official addons [here](https://github.com/ServerSelectorX/Connector-Addons/archive/master.zip) (extract after downloading). These instructions are also applicable for unofficial addons.

1. An addon looks like a folder with a couple of files in it. If you have a zip file, make sure to extract it first.
2. Put all addons you want in `/plugins/SSX-Connector/addons`. Your SSX-Connector directory should look like this:
```
SSX-Connector
└── addons
    ├── ExampleAddon
    │   ├── code.class
    │   └── info.yml
    └── OtherAddon
        ├── code.class
        └── info.yml
```

Note: Do not copy the zip into the addons folder, copy folder(s) inside that zip into the addons folder.