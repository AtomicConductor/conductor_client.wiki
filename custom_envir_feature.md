### Custom Environment Variables  

In a similar fashion to how plugin files can be included for upload via the config.yml file, environment variables may also be specified:  

```
environment:
 - MR_MACKEY_SAYS="drugs are bad"
 - PATH=/Users/RubinFarr/bin:$PATH
```

These variables will be set during job execution. There has also been a flag added to conductor submit to specify on an individual submission basis:

```
conductor submit --cmd "echo My Spoon is Too Big" --env ERR=mooninite CARL=human
```