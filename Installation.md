Build
===
First, set the  
* `DRAT_HOME` (e.g. `~/drat/deploy`),  
* `JAVA_HOME` (e.g. `readlink -f /usr/bin/java | sed "s:bin/java::"`), and  
* `GANGLIA_URL` (e.g. `http://zipper.jpl.nasa.gov/ganglia/`)  
environment variables. You should also set the variables below, but they aren't mandatory.

Then, you can build DRAT in a few steps, substituting `~/drat/` with your preferred install directory:

1. `mkdir -p ~/drat/deploy`
2. `mkdir -p ~/drat/src`
3. `cd ~/drat/src`
4. `git clone https://github.com/chrismattmann/drat.git .`
5. `mvn install`
6. `tar -C ../deploy/ -xvzf distribution/target/dms-distribution-0.1-bin.tar.gz`
7. See the wiki on [how to run DRAT](https://github.com/chrismattmann/drat/wiki/How-to-Run).  

Useful Environment Variables
===
The following useful environment variables are set by RADIX but can be overwritten
on a per DRAT install basis. Here's the default config, feel free to change/override
in your own environment.

```
setenv DRAT_HOME ~/drat/deploy
setenv GANGLIA_URL http://zipper.jpl.nasa.gov/ganglia/
setenv FILEMGR_URL http://localhost:9000
setenv WORKFLOW_URL http://localhost:9001
setenv RESMGR_URL http://localhost:9002
setenv WORKFLOW_HOME $DRAT_HOME/workflow
setenv FILEMGR_HOME $DRAT_HOME/filemgr
setenv PGE_ROOT $DRAT_HOME/pge
setenv PCS_HOME $DRAT_HOME/pcs
setenv FMPROD_HOME $DRAT_HOME/tomcat/webapps/fmprod/WEB-INF/classes/
```

Runtime Requirements - If you are on a Mac
==

You will need [GNU Sed](https://www.gnu.org/software/sed/). You can install it with [Brew](http://homebrew.org/) as described [here](https://stackoverflow.com/questions/30003570/how-to-use-gnu-sed-on-mac-os-x).