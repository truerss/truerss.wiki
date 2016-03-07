# How to install

1. Install java for you OS: [oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) or [openjdk](http://openjdk.java.net/)

2. Download latest release of Truesrs app: [download](https://github.com/truerss/truerss/releases)

3. Create sample config

```conf
// Sample config (with sqlite backend)
truerss {
  port = 8000
  host = localhost
  wsPort = 8080
  update-parallelism = 10
  db {
    backend = sqlite
    port = ""
    host = ""
    dbname = "/path/to/dbName.db"
    username = ""
    password = ""
  }
  plugins = {}
}
``` 
4. Run with `java -jar truerss-${version}.jar`


# I want to place config in another place not in default directory 

($USER_HOME/.truerss by default)

Then you should start applocation with `-d` or `--dir` options: 

`java -jar truerss-${version}.jar -d /path/to/new-config-dir`

# What databases truerss supported

At the current moment Truerss support: sqlite, postgresql, and mysql

# How to use plugins

Just download [plugin](https://github.com/truerss?utf8=%E2%9C%93&query=plugin) and place into `config-directory/plugins`. 

### Note for some plugins you should define config don't forget about it


# Application uses many memory 

Run application with `-Xmx` setting: `java -jar -Xmx150m truerss-${version}.jar`

# How to regulate number of concurrent updates

with `update-parallelism` setting (default value set to 10)  



