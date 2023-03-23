## Restore database
* Dump the productive (or another instance) of geocat.ch into a file. Make sure to exclude all tables without read rights.
```bash
pg_dump.exe --file "C:\\Users\\U80829~1\\test" --host "database-lb.geocat.swisstopo.cloud" --port "5432" --username "username" --no-password --verbose -W --format=c --blobs --exclude-table=messageproducerentity --exclude-table=translations --exclude-table=metadatanotifications --exclude-table=metadatanotifiers --exclude-table=serviceparameters --exclude-table=services --exclude-table=s_copy --exclude-table=*_seq --exclude-table=*_sequence --exclude-table-data=spatialindex_gid_seq --schema "public" "geocat-prod"
```
* Create a new empty postgreSQL database on the local environment
* Restore the dumped database
* Run the following SQL to update sequences: https://github.com/geoadmin/geocat/blob/geocat_4.2.x/web/src/main/webapp/WEB-INF/classes/setup/sql-geocat/v4/geocatch-to-gn404-before-startup.sql#L218-L280
* Erase encrypted values in table settings
```sql
select * from settings where encrypted = 'y'
```

## Install geocat & elastic search
Download geocat locally
```bash
git clone --depth 3 --recursive https://github.com/benoitregamey/geocat.git
```
Set up local connection to es instance. In the root `pom.xml` file, change the following parameters to `http` and `localhost`:
```xml
<es.protocol>http</es.protocol>
<es.port>9200</es.port>
<es.host>localhost</es.host>
```
Install geocat
```bash
cd geocat
mvn clean install -DskipTests
```
Install es
```bash
cd es
mvn install -Pes-download
```

## Run es and geocat
es
```bash
cd es
mvn exec:exec -Des-start
```
geocat
```bash
cd ../web
mvn jetty:run
```

## Create bash start-up files
One for es `startup_es.sh`
```bash
cd /Users/benoitregamey/Desktop/geocat/es
mvn exec:exec -Des-start
```
One for geocat `startup_geocat.sh` with connection to the local postgreSQL database
```bash
export GEONETWORK_DB_TYPE=postgres
export GEONETWORK_DB_NAME=db-name
export GEONETWORK_DB_USERNAME=db-username
export GEONETWORK_DB_PASSWORD=db-password
export GEONETWORK_DB_HOST=localhost
export GEONETWORK_DB_PORT=5432
export ENCRYPTOR_PASSWORD=123456

cd /Users/benoitregamey/Desktop/geocat/web

mvn jetty:run
```
And a third one that starts the two previous ones `startup.sh`
```bash
cd /Users/benoitregamey/Desktop/geocat
open -a Terminal.app startup_es.sh & open -a Terminal.app startup_geocat.sh
```
⚠️ To be able to run this bash files, make sure to set up your computer to open `.sh` file with the terminal app. In addition, run the following commands:
```bash
chmod a+x startup_es.sh
chmod a+x startup_geocat.sh
chmod a+x startup.sh
```
