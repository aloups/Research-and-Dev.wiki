PostgreSQL is available in all Ubuntu versions by default, but it doesn’t guarantee automatic updates when new releases come out. The local repository only has “snapshots” of a specific version. The best practice is to install the software from the PostgreSQL Apt Repository.

The PostgreSQL Apt Repository provides the latest PostgreSQL version, as well as all previous server packages, extensions, and modules.

**Step 1: Add PostgreSQL Repository**

To install from the official repository, you first need to add it to your system.

Import the GPG repository key with the commands:

_**sudo apt-get install wget ca-certificates**_

_**wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -**_

_**import postgresql apt repository**_

Then, add the PostgreSQL repository by typing:

_**sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" >> /etc/apt/sources.list.d/pgdg.list'**_


**Step 2: Update the Package List**

After adding the official PostgreSQL repository, make sure to update the package list. Doing this ensures you install the latest PostgreSQL package.

_**sudo apt-get update**_


**Step 3: Install PostgreSQL**

To install PostgreSQL and the PostgreSQL contrib package (which provides additional features), use the following command:

_**sudo apt-get install postgresql postgresql-contrib**_

command to install postgresql on ubuntu

