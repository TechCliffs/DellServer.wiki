RACADM Server Configuration File Commands
# Sample Commands

## RACADM Remote


## RACADM Local
> racadm get -f (filename) -t (type)
> racadm get -f R640master -t xml - clone
The default local export file location:
* Ubuntu: User Home directory 
* Windows: -...-
# Export Location:
## CIFS
## NFS
## Local
* Ubuntu: User Home directory 
* Windows: -...-

# Commands options
* -f <filename> — This option enables you to save the RAC configuration to a file. and also enables the subcommand to write the device configuration to a file. This option is not supported in Firmware RACADM interface.
* -u — Specifies user name of the remote share from where the file must be exported.
* -p — Specifies password for the remote share from where the file must be exported.
* -l — Specifies network share location from where the file must be exported.
* -t — Specifies the file type that must be exported. Valid values are xml and ini. These options are not case-sensitive. ini exports the legacy configuration file. The ini file cannot be exported to a remote share. If -t is not specified, then the ini file is exported.
* NOTE: To import or export .xml config files, Lifecycle Controller version 1.1 or later is required.
* --clone — Gets the configuration .xml files without system-related details such as Service Tag. The .xml file received does not have any virtual disk creation option.
* --replace — Gets the configuration .xml files with the system-related details such as Service Tag.
* -c — Specifies the FQDD or list of FQDDs separated by ',' of the components for which the configurations should be exported. If this option is not specified, the configuration related to all the components are exported.
* --includeph — Specifies that the password hash should be included in the exported configuration .xml file.


