
# Deploying SeleXor
SeleXor is designed as an external service for a Seattle Clearinghouse. As such, the main clearinghouse does not need to be configured to enable SeleXor.  These instructions will allow you to easily update your version of SeleXor.

We will create our folder in `/home/selexor/`, though you can feel free to create it anywhere you want.  By the end of this tutorial, your directory structure should look something like this:
```
/home
  /selexor
    /configs
    /public
    /seattlelib
    /seattletrunk
    /selexortrunk
```
# Dependencies
SeleXor has various dependencies that must be available. Make sure these dependencies are in your PYTHONPATH.
 * Seattle Standard Library
 * [Seattle Clearinghouse XMLRPC Client](https://seattle.cs.washington.edu/wiki/SeattleGeniClientLib)
 * M2Crypto (Required for SSL)
 * MySQL
 * MySQLdb (python-mysqldb)

## Prepare the Seattle Library

You must have a folder containing the Seattle library, `seattlelib`.  To do this, you must have checked out a local copy of the Seattle project's svn repository.  You can find instructions on how to do this [here](https://seattle.cs.washington.edu/wiki/Local/RepoAccess).  Once you have that done, go into the Seattle repository's trunk branch, and run the following command, where  `seattlelib` is the location you have chosen to house the Seattle Library.

```sh
$ python preparetest.py /path/to/seattlelib
```

## Checking Out SeleXor

Check out the latest version of SeleXor from the svn repository: https://selexor.poly.edu/svn/project/.

## Creating the Configuration File
Next, you must create a **configuration file** for your instance of SeleXor.  You will find a file called `default.conf`. Make a copy of this file and name it whatever you want, keeping the .conf extension intact. This configuration file should be placed outside `/home/selexor/public/` folder.  For this example, we will call it `example.conf`. These values must be modified for your instance of SeleXor to work correctly. See [[#customizing|Customizing SeleXor]] for more information on how to set these values.
 * http_port
 * nodestate_transition_key_fn
 * xmlrpc_url
 * allow_ssl_insecure

Additionally, SeleXor needs access to MySQL tables as well.  You need to also define these values:
 * dbname
 * dbusername
 * dbpassword

Optionally, you should also change the values in the [[#Substituttions|substitution section]] of your configuration file.

## Prepare the MySQL tables
SeleXor stores data on MySQL tables, so we must set up the proper databases and user accounts for it.  Log onto MySQL and issue the following commands, replacing the text in brackets with the respective values.  Be sure to not use any trailing spaces in the password, as the configuration loader strips these away.

```sql
CREATE DATABASE [databasename];
CREATE USER '[accountname]'@'localhost' IDENTIFIED BY '[accountpassword]';
GRANT ALL ON [databasename].* TO '[setupacctname]'@'localhost';
```

## Putting it all together
Create a folder named `public`.  This will be where the running SeleXor files will be located.  Copy the contents of the selexor svn repository here, then copy over your configuration files.

## Starting SeleXor
It is recommended to create a script to perform the actions within this section.  Make sure that the seattlelib is in your pythonpath, as well as the clearinghouse XMLRPC client.
```sh
PYTHONPATH=/home/selexor/seattlelib/:/home/selexor/seattletrunk/trunk/seattlegeni/xmlrpc_clients/:$PYTHONPATH
export PYTHONPATH
```

First start the database prober:
```
$ python selexordatabase.py example
```


You can now start SeleXor by running the following commands on your shell. You pass the name of the configuration file as an argument.  Use of ```screen``` is recommended here, so that output from the two programs are isolated.
```
$ python selexorweb.py example
```

Congratulations, you have successfully set up SeleXor! You can stop the server by pressing `Ctrl+C`. Please allow SeleXor some time to terminate any current requests, as well as save the current state of the database to disk. On subsequent runs, SeleXor will **reload** this database data from disk before searching for fresh vessel data.


# Customizing SeleXor #customizing
You can change how SeleXor behaves by creating a custom configuration file. The configuration file is split into two parts: the configuration part and the substitution part. Comments may be inserted after a '#' character. Every line in the configuration file is in the following format:
```
keyname: keyvalue # insert comment here
```

This section gives descriptions on each key that SeleXor recognizes in each configuration file, and how to configure them.

## Configuration Options
The configuration part contains values that directly influence how SeleXor will behave. All configuration keys are in **lowercase**.
### allow_ssl_insecure
To allow insecure mode, type `True` in this field. While SeleXor will function when you don't use SSL, it makes SeleXor vulnerable to man-in-the-middle attacks. As stated in the Dependencies section, if this flag is unset, M2Crypto must be installed.

### dbname
The name of the database that selexor should interface against.  This must be identical to the one used in the database creation step.

### dbpassword
The password that SeleXor should use to authenticate with MySQL.  This must be identical to the one used in the database creation step.

### dbusername
The username that SeleXor should use to authenticate with MySQL.  This must be identical to the one used in the database creation step.

### http_port
The port that the http server will listen on for incoming connections.

### nodestate_transition_key_fn
The name of the file containing the nodestate transition key for your clearinghouse.

### xmlrpc_url
The URL of the XMLRPC server for your clearinghouse.


## Substitutions
SeleXor uses the substitution part of the configuration file to modify the web UI template. These values should be changed so that your clearinghouse name is visible, links point to the correct location, etc. All substitution keys are in **CAPS**.

### CLEARINGHOUSE_NAME
The name of your Clearinghouse. This doesn't serve much purpose except for being eyecandy for your users.

### CLEARINGHOUSE_URI
This is the base uri of your clearinghouse's web-based interface. SeleXor sends users here for various purposes, including when users don't have their login credentials. For the Seattle Clearinghouse, this would be `https://seattlegeni.cs.washington.edu/geni/`.

