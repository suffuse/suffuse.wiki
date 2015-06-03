# /usr/bin/lsbom (OS X)
## Each of these is a root
```
% ls -1 /private/var/db/receipts/*.bom
/private/var/db/receipts/ContactsSyncWithGroups.bom
/private/var/db/receipts/SemanticMergeTool.bom
/private/var/db/receipts/ch.ilijatovilo.Retina-Icon-Binder.bom
...
/private/var/db/receipts/org.virtualbox.pkg.virtualboxcli.bom
/private/var/db/receipts/uk.co.dssw.authbuddy.bom
/private/var/db/receipts/wifiexplorer.bom
```

## Each root holds a filesystem
```
% lsbom -lfm /private/var/db/receipts/SemanticMergeTool.bom
/Contents/Info.plist                     100644 0/0 1531
/Contents/MacOS/semanticmerge            100755 0/0 4046760
/Contents/MonoBundle/._semantic.log.conf 100655 0/0 0
...
/Contents/Resources/samples/VB.Net/Socket_Deeper/src.vb 100755 0/0 884
/Contents/Resources/saveandexitgrey.png                 100644 0/0 835
/Contents/Resources/warningwithsemantic.png             100644 0/0 842
```
