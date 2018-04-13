# Display brain structure with overlaid activity 

## Preparation
FreeSurfer reconstruction on the individual's brain should be provided. You need to set the environment variable `$SUBJECTS_DIR` correctly. In Matlab you may do this:
```
setenv('SUBJECTS_DIR','/Users/my_name/subjects');
``` 
Here we assume that all subjects with completed FreeSurfer reconstructions are in folders inside `/Users/my_name/subjects`.
