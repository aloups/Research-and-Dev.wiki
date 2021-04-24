Verify what version of Ubuntu you are running

_**sudo lsb_release -a **_

Add Respository to sources.list
You'll need to replace the nickname below with what you are running. Note to replace the word trusty with whatever version lsb states
Helper on ​http://www.postgresql.org/download/linux/ubuntu/
For xenial (16.04.4 LTS)

_**sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt xenial-pgdg main" >> /etc/apt/sources.list'**_

Add Keys
_**wget --quiet -O - http://apt.postgresql.org/pub/repos/apt/ACCC4CF8.asc | sudo apt-key add -**_
_**sudo apt update**_


Install only commandline tools
If you only want the commandline tools and don't want to install the whole server or you want to use a newer version of the commandline tools (shp2pgsql, raster2pgsql)

_**sudo apt-cache policy postgis #gives list of versions**_
_**sudo apt install postgis --no-install-recommends**_

_#if you'd prefer to install a specific version where 2.4.3+dfsg-4 replace with your desired version from cache policy list_
_sudo apt install postgis=2.4.3+dfsg-4  --no-install-recommends_

**Install**

The following will install postgresql 10, PostGIS 2.4, PGAdmin4, pgRouting 2.6 and additional supplied modules including the adminpack extension:

_**sudo apt install postgresql-10**_
_**sudo apt install postgresql-10-postgis-2.4 **_
_**sudo apt install postgresql-10-postgis-scripts**_

#to get the commandline tools shp2pgsql, raster2pgsql you need to do this

_**sudo apt install postgis**_

To get pgRouting

# Install pgRouting 2.6 package 
_**sudo apt install postgresql-10-pgrouting**_

Enable Adminpack
While in terminal, log in to the psql console as postgres user:

_**sudo -u postgres psql**_
_**CREATE EXTENSION adminpack;**_

Never install PostGIS in the postgres database, create a user database You can also enable the PostGIS extension here (or with the GUI as described below):

_**sudo -u postgres psql**_
_**CREATE DATABASE gisdb;**_
_**\connect gisdb;**_

_**CREATE SCHEMA postgis;**_
_**ALTER DATABASE gisdb SET search_path=public, postgis, contrib;**_
_**\connect gisdb;  -- this is to force new search path to take effect**_
_**CREATE EXTENSION postgis SCHEMA postgis;**_
_**SELECT postgis_full_version();**_


Installing postgis_sfcgal, if you need advanced 3D support

_**CREATE EXTENSION postgis_sfcgal SCHEMA postgis;**_
_**SELECT postgis_full_version();**_


Install pgRouting

_**CREATE  EXTENSION pgrouting SCHEMA postgis;**_
_**SELECT * FROM pgr_version();**_

***

more [install complet PostGIS](https://trac.osgeo.org/postgis/wiki/UsersWikiPostGIS24UbuntuPGSQL10Apt)