# Overview

This gem was originally a supplement to the old DBI library, allowing you to avoid hard-coding passwords in your programs that make database connections. These days it can still be used as a general password storage mechanism for other types of connections, e.g. ssh, ftp, etc. It can even handle GPG encrypted files, which I would generally recommend.

Under the hood it relies on the presence of a `.dbrc` file.

If you want to use it as a general password storage mechanism, then simply think of the "database" field as a symbolic name for that entry.

## Requirements

* gpgme

MS Windows users have these additional requirements:

* sys-admin
* win32-file-attributes
* win32-dir
* win32-process

## Installation
   gem install dbi-dbrc

## Synopsis
```ruby
  require 'dbi/dbrc'
  include DBI

  dbrc = DBRC.new('mydb')

  # or

  # .dbrc file in home directory
  dbrc = DBRC.new('mydb', 'someUser')

  # .dbrc file in some other directory
  dbrc = DBRC.new('mydb', 'someUser', '/some/other/dir')

  # .dbrc file is GPG encrypted, give it the password
  dbrc = DBRC.new('mydb', 'someUser', Dir.home, :password => 'XXXXXX')

  puts dbrc.db
  puts dbrc.user
  puts dbrc.driver
  puts dbrc.timeout
  puts dbrc.max_reconn
  puts dbrc.interval
  puts dbrc.dsn
```

## Detailed Description

This gem relies on a file in your home directory called ".dbrc", and it is meant to be analogous to the ".netrc" file used by programs such as telnet. The .dbrc file has several conditions that must be met or it will fail:

* Permissions must be set to 600 (Unix only).
* Must be hidden (MS Windows only).
* Must be owned by the current user.
* Must have database, user and password. Other fields are optional.
* Must be in the following space-separated format (in the 'plain' version):

### Sample Format

```
database user password driver timeout maximum_reconnects interval

mydb     dan  mypass   oracle 10      2                  30
```

You may include comments in the .dbrc file by starting the line with a "#" symbol.

A failure in any of the rules mentioned above will result in a `DBRC::Error` being raised. In addition, the file may also be encrypted on MS Windows systems, in which case the file will automatically be (temporarily) decrypted.

The format for XML (using the example above) is as follows:

```xml
   <dbrc>
     <database name="mydb">
       <user>dan</user>
       <password>mypass</password>
       <driver>oracle</driver>
       <interval>30</interval>
       <timeout>10</timeout>
       <maximum_reconnects>2</maximum_reconnects>
     </database>
   </dbrc>
```

The format for YAML is as follows:

```yaml
   - mydb:
      user: dan
      password: mypass
      driver: oracle
      interval: 30
      timeout: 10
      max_reconn: 2
```

### Final Thoughts

This is an old gem that I don't use much any more, but I will keep it up to date until I retire. :)