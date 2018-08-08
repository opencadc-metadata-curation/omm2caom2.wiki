In an empty directory:

* This is the working directory, so it should probably have some space.

* In the master branch of this repository, find the files Dockerfile, docker-entrypoint.sh, and config.yml. Copy these files to the working directory.
  * Make docker-entrypoint.sh executable.
  * config.yml is configuration information for the ingestion. It will work with the files named and described in this wiki. It contains:
    * working directory - this is the value on the container. It can change based on a Dockerfile directive, or the docker run command.
    * netrc_filename - this is the name of the netrc file supplied to the container. It must be a fully-qualified name.
    * resource_id - this identifies which service to use for metadata storage (caom2repo commands)
    * todo_file_name - this is the name of the file containing the list of file ids to process
    * use_local_files - when True, this will look for files in the working directory. When False, this will retrieve metadata and data from CADC. When True, the md5 checksum for the local file will have to match the md5 checksum for the file stored at CADC. This check is done for the 'store', 'ingest', and 'modify' task types.
    * logging_level - set it to one of DEBUG, INFO, WARN, ERROR, depending on how much output you'd like
    * log_to_file - set it to True if you want an obs_id.log file for each work item
    * log_file_directory - set a fully qualified value - log and footprint files will be written here. Create this directory before running the application.
    * success_log_file_name - the filename where successes are written, default is 'success_log.txt'. This file is written in the log_file_directory.
    * failure_log_file_name - the filename where failures are written, default is 'failure_log.txt'. This file is written in the log_file_directory.
    * retry_file_name - the filename where observation ids are written if there was a failure in omm_run for the entry. This file is written to the log_file_directory, if use_local_files is set to True. Otherwise, see the failure_log_file_name, which includes file names for failures.
    * stream - set it to 'raw', I think, if using the Task Type 'store'
    * task_types - the possible options: 'scrape', 'store', 'ingest', 'modify', 'augment'.
      * use 'scrape' by itself when you want to test CAOM model observation creation - the output will be written to the working directory
      * use 'scrape', 'modify' when you want to test preview and footprint generation locally as well
      * use 'store', 'ingest', 'modify' with use_local_files set to True, when you want to store data to CADC from the working directory, as well as create the CAOM model observations, and enhance them with previews
      * use 'ingest', 'modify' with use_local_files set to True, when the data is already at CADC, but you want to update something in the metadata for the records
      * use 'ingest', 'modify' with use_local_files set to False, when you need to update existing records at CADC
      * use 'augment' with use_local_files set to False, when you need to update existing records at CADC. Implementation details - this is different from 'ingest' because it will not delete an existing record from the CAOM2 repository, it uses the client library implementations, as opposed to executing the caom2-repo and cadc-data command line applications, and it uses proxy certificates.
      * use 'store' to update files at CADC, without updating any of the associated metadata

* In this directory, create a file name test_netrc. This is the expected .netrc file that will have the credentials required for the caom2repo and data services. These credentials allow the user to read, write, and delete CAOM2 observations using caom2repo, and read file header metadata and files from data. This file should have content that looks like the following: 
```
machine sc2.canfar.net login canfarusername password canfarpassword
```
*
  * Replace sc2.canfar.net with the hostname for the service that requires credentials. 
  * Replace canfarusername and canfarpassword with your CADC username and password values. 
  * The permissions for this file must be 600 (owner rw only).
  * The man page for [netrc](https://www.systutorials.com/docs/linux/man/5-netrc/)
  * The name and location of this file may be changed by modifying the netrc_filename entry in the config.yml file. This entry requires a fully-qualified pathname.

* The ways to tell this tool the work to be done:
  * 1 - provide a file containing the list of file ids to process, one file id per line,  and the config.yml file containing the entries 'use_local_files' set to False, and 'task_types' set to -ingest -modify. The 'todo' file may provided in one of two ways:
    *  named 'todo.txt' in this directory, as specified in config.yml, or
    *  as the fully-qualified name with the --todo parameter
  * 2 - provide the files to be processed in the working directory, and the config.yml file containing the entries 'use_local_files' set to True, and 'task_types' set to -store -ingest -modify. 
    * The store task does not have to be present, unless the files on disk are newer than the same files at CADC.

* To build the container image, run this:

```
docker build -f Dockerfile -t omm_run_cli ./
```

To run the application:

```
user@dockerhost:<cwd># docker run -v <cwd>:/usr/src/app --rm --name omm_run_cli -ti omm_run_cli omm_run
```

To run the application with the todo file as a command-line parameter:

```
user@dockerhost:<cwd># docker run -v <cwd>:/usr/src/app --rm --name omm_run_cli -ti omm_run_cli omm_run --todo list_of_obs_ids.txt
```

To debug the application from inside the container:

```
user@dockerhost:<cwd># docker run -v <cwd>:/usr/src/app --rm --name omm_run_cli -ti omm_run_cli /bin/bash
root@53bef30d8af3:/usr/src/app# omm_run
```

