### Plugin support

You may now upload custom plugins for Maya and/or other software that may be required for jobs to run correctly. This has been exposed via the config.yml file in your client area. You can specify the files like so:

config.yml:  
```
upload_files:  
   -  /home/user/plugins/MyMayaPlugin.so  
   -  /usr/autodesk/maya2014/vray/neat_plugin.so
```

Just before your job starts, these files will be copied to an identical location on the cloud instance. The idea is, if it works on your machine it should work on ours! 



